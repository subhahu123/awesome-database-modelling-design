# E-Commerce: Order + Inventory + Payment Database Modelling

## 1) Core entities

- `users`, `addresses`
- `products`, `product_variants`
- `inventory_reservations`
- `carts`, `cart_items`
- `orders`, `order_items`
- `payments`, `payment_events`

## 2) Reference schema (MySQL/PostgreSQL-friendly)

```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE product_variants (
  variant_id BIGINT PRIMARY KEY,
  product_id BIGINT NOT NULL,
  sku VARCHAR(64) UNIQUE NOT NULL,
  price_cents BIGINT NOT NULL,
  currency CHAR(3) NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE inventory_reservations (
  reservation_id BIGINT PRIMARY KEY,
  variant_id BIGINT NOT NULL,
  order_id BIGINT,
  quantity INT NOT NULL,
  status VARCHAR(20) NOT NULL, -- RESERVED | CONFIRMED | RELEASED
  expires_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (variant_id) REFERENCES product_variants(variant_id)
);

CREATE TABLE orders (
  order_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  status VARCHAR(20) NOT NULL, -- PENDING | CONFIRMED | CANCELLED | FULFILLED
  subtotal_cents BIGINT NOT NULL,
  tax_cents BIGINT NOT NULL,
  shipping_cents BIGINT NOT NULL,
  total_cents BIGINT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE order_items (
  order_item_id BIGINT PRIMARY KEY,
  order_id BIGINT NOT NULL,
  variant_id BIGINT NOT NULL,
  quantity INT NOT NULL,
  unit_price_cents BIGINT NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders(order_id),
  FOREIGN KEY (variant_id) REFERENCES product_variants(variant_id)
);

CREATE TABLE payments (
  payment_id BIGINT PRIMARY KEY,
  order_id BIGINT NOT NULL,
  provider VARCHAR(30) NOT NULL,
  provider_ref VARCHAR(255) UNIQUE,
  amount_cents BIGINT NOT NULL,
  currency CHAR(3) NOT NULL,
  status VARCHAR(20) NOT NULL, -- INITIATED | AUTHORIZED | CAPTURED | FAILED | REFUNDED
  idempotency_key VARCHAR(100) UNIQUE NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

## 3) Important indexes

```sql
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);
CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_reservation_variant_status ON inventory_reservations(variant_id, status);
CREATE INDEX idx_payments_order_status ON payments(order_id, status);
```

## 4) Key modelling decisions

- Keep **price snapshot** in `order_items.unit_price_cents` to preserve historical correctness.
- Treat inventory as **reservation workflow** instead of direct decrement.
- Use `idempotency_key` for payment retries.

## 5) Concurrency interview exercise: prevent inventory overselling

Consider two checkout requests trying to reserve the final unit of a product. A common implementation reads the inventory count, checks whether it is positive, then decrements it. Both requests can read the same count before either updates it, so the check is not sufficient.

### Database invariant

Introduce a stock balance per variant. For simplicity, this example tracks units available for new reservations rather than the physical on-hand count.

```sql
CREATE TABLE inventory_balance (
  variant_id BIGINT PRIMARY KEY REFERENCES product_variants(variant_id),
  available_quantity INT NOT NULL CHECK (available_quantity >= 0)
);
```

Use a conditional update inside the same transaction that creates the reservation:

```sql
BEGIN;

UPDATE inventory_balance
SET available_quantity = available_quantity - :quantity
WHERE variant_id = :variant_id
  AND available_quantity >= :quantity;

-- Application checks that exactly one row was affected.
-- If zero rows were affected, roll back and report insufficient inventory.
-- Otherwise insert the reservation before committing.
INSERT INTO inventory_reservations
  (reservation_id, variant_id, order_id, quantity, status, expires_at)
VALUES
  (:reservation_id, :variant_id, :order_id, :quantity, 'RESERVED', :expires_at);

COMMIT;
```

This is application-controlled transaction pseudocode: bind parameters through your database driver, validate that the requested quantity is positive, execute the insert only if the update affected one row, and roll back on any error. Concurrent updates to the same database row are serialized by the database. Handle serialization or deadlock errors according to the database's retry strategy.

### Follow-up questions

- How would you release an expired reservation exactly once? Consider a conditional state transition from `RESERVED` to `RELEASED` and stock restoration in the same transaction.
- How would you prevent duplicate reservations if a client retries after losing the response? Consider a unique idempotency key.
- How would you reserve multiple SKUs atomically? Consider consistent lock ordering and all-or-nothing rollback.
- How would you test two transactions against a stock balance of one? Start both requests together and assert that exactly one reservation succeeds.

For an in-memory implementation of the same race condition, try the [LLDCoding inventory reservation exercise](https://www.lldcoding.com/problems/inventory-reservation-race). Compare application synchronization with database-enforced correctness.
