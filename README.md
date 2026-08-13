# Swagger Aggregation Test Fixtures

Two small, independent OpenAPI 3 specs for exercising the aggregation feature in
[`swagger-editor-github`](https://github.com/taljacob2/swagger-editor-github): each one stands in for a
separate microservice, and they deliberately collide on a couple of names so the merge's
conflict-resolution logic actually gets tested, not just a clean union.

- [`users.yaml`](users.yaml) — "Users" service: `GET /users`, `GET /profile`, `User` schema
- [`orders.yaml`](orders.yaml) — "Orders" service: `GET /orders`, `GET /profile`, `User` schema (different shape)

Both define `/profile` and a `User` schema, so aggregating them should prefix both into
`/users/profile` + `/orders/profile` and `UsersUser` + `OrdersUser` (or similar, based on whatever
service names you type in when adding each URL) — while `/users`, `/orders`, and `Order` stay
unprefixed since only one service defines each.

## Usage

Raw URLs to paste into the Aggregate → Manage Sets → New Set form:

```
https://raw.githubusercontent.com/taljacob2/swagger-aggregation-test-fixtures/main/users.yaml
https://raw.githubusercontent.com/taljacob2/swagger-aggregation-test-fixtures/main/orders.yaml
```
