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

A **recursive** two-hop chain across three files — nothing in the response schema is written out
by hand, it's entirely pulled in via `$ref`, and resolving it fully requires the tool to follow a
reference *inside* a reference:

- [`ref-main.yaml`](ref-main.yaml) — `/order-with-user`'s response schema is a direct `$ref` to
  `ref-user.yaml`'s `User` schema. Nothing else.
- [`ref-user.yaml`](ref-user.yaml) — defines `User` directly, but `User.order` is itself a `$ref`
  into `ref-order.yaml`'s `Order` schema.
- [`ref-order.yaml`](ref-order.yaml) — defines `Order` directly; the chain terminates here.

This mirrors [`swagger-editor-gitlab`'s `docs/RefRecursiveResolve.md`](https://github.com/taljacob2/swagger-editor-gitlab/blob/main/docs/RefRecursiveResolve.md)
example, adapted to plain `raw.githubusercontent.com` URLs since this architecture has no proxy.

Raw URL to open directly in the editor (File → Import URL):

```
https://raw.githubusercontent.com/taljacob2/swagger-aggregation-test-fixtures/main/ref-main.yaml
```

Once loaded, use File → Download Resolved YAML/JSON (or the editor's own bundled/preview view) to
confirm the response schema actually expands into `User` (`id`, `name`, `order`) with `order`
itself expanded into the full `Order` shape (`id`, `item`) — not left as one or two unresolved
`$ref` strings. Since this repo is public, resolution should work with no token entered at all.
