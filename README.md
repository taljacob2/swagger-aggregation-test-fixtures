# Swagger Aggregation Test Fixtures

Small OpenAPI 3 specs for exercising two different features of
[`swagger-editor-github`](https://github.com/taljacob2/swagger-editor-github) — **aggregation**
(merging independent specs) and **`$ref` bundling** (one spec pulling schemas from others) — since
those are different mechanisms that shouldn't be confused with each other.

## For aggregation

- [`users.yaml`](users.yaml) — "Users" service: `GET /users`, `GET /profile`, `User` schema
- [`orders.yaml`](orders.yaml) — "Orders" service: `GET /orders`, `GET /profile`, `User` schema (different shape)

Both define `/profile` and a `User` schema, so aggregating them should prefix both into
`/users/profile` + `/orders/profile` and `UsersUser` + `OrdersUser` (or similar, based on whatever
service names you type in when adding each URL) — while `/users`, `/orders`, and `Order` stay
unprefixed since only one service defines each.

Raw URLs to paste into the Aggregate → Manage Sets → New Set form:

```
https://raw.githubusercontent.com/taljacob2/swagger-aggregation-test-fixtures/main/users.yaml
https://raw.githubusercontent.com/taljacob2/swagger-aggregation-test-fixtures/main/orders.yaml
```

## For `$ref` bundling

- [`main.yaml`](main.yaml) — not a microservice of its own; its `/order-with-user` response
  `$ref`s straight into `orders.yaml`'s `Order` schema and `users.yaml`'s `User` schema via full
  `raw.githubusercontent.com` URLs.

Raw URL to open directly in the editor (File → Import URL):

```
https://raw.githubusercontent.com/taljacob2/swagger-aggregation-test-fixtures/main/main.yaml
```

Once loaded, use File → Download Resolved YAML/JSON (or the editor's own bundled/preview view) to
confirm the `Order` and `User` schemas actually got pulled in from the other two files rather than
staying as unresolved `$ref` strings. Since this repo is public, resolution should work with no
token entered at all.
