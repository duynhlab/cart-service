# AGENTS.md

`cart-service` owns each user's cart items, their quantities, the price
snapshot taken when they were added and the totals derived from them. The
catalog and current prices belong to `product-service`, stock and availability
to `inventory-service`, and the order the cart becomes to `order-service` and
`checkout-service`. This file holds what is true of this repository; the shared
Go rules live in the [duynhlab plugin](https://github.com/duynhlab/skills)
(`go-*` skills).

## Contract

- **Canonical contract:** [`homelab/docs/api/cart.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/cart.md);
  shared rules in [`api.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/api.md).
- This repository implements the contract and does not define it. When the two
  disagree, classify the mismatch with
  [Resolving a mismatch](https://github.com/duynhlab/homelab/blob/main/docs/api/README.md#resolving-a-mismatch)
  before changing either side. An implementation that violates the intended
  contract blocks the release tag.
- The contract and this code change together, in one change set or a PR pair;
  designed but undeployed behaviour is marked `Planned` in the contract.
- No route, RPC, payload or error inventory belongs here. Manifests, gateway
  routing, NetworkPolicy and database topology live in
  [homelab](https://github.com/duynhlab/homelab).

**Known open mismatch:** the contract is internally inconsistent about the legacy
order→cart pricing hop. Its Known gaps section says the hop was removed; its
Technical debt row, its diagram and its callers table still list it. The removal
is the current truth. Treated as a canonical-doc gap to fix in homelab, not a
reason to keep documenting a caller that no longer exists.

## Build, test, lint

CI runs these; a green local run means a green pipeline.

```bash
go build ./...
go vet ./...
go test -race ./...
go test -tags=integration ./internal/core/repository/...   # needs Docker (testcontainers)
golangci-lint run
```

Sonar new-code coverage must be ≥80%. The shared Sonar workflow excludes
`**/cmd/**`, `**/internal/core/database.go`, `**/db/migrations/**` and mocks;
repository code counts through the merged integration coverage, so a new
repository method needs an integration test.

To build against an unreleased `pkg`, add one commented `replace` line per
`pkg` module, as the trailer in `go.mod` shows.

## Architecture

Three layers, dependencies one way: transport (`internal/web/v1/` for private
customer HTTP routes and the internal clear, `internal/grpc/v1/` for east-west
reads) → logic (`internal/logic/v1/`) → core (`internal/core/` for the domain
model, repository interface and Postgres implementation over `cart_items`).

Both transports always run. `github.com/duynhlab/pkg/authmw` verifies JWTs.
The web layer must not mint its own span: otelgin already opened the server
span and owns its lifecycle, so annotate it, never end it.

The init container reuses the app image with `args: ["migrate"]`. The `seed`
subcommand loads development-only demo data.

## Invariants

Rules an implementer can violate at the keyboard.

- **Money crosses from float dollars to integer minor units exactly once, at the
  gRPC boundary**, rounding half-away-from-zero there and nowhere else. Storage
  and the browser JSON stay float; the wire contract stays integer. A second
  conversion anywhere is a rounding bug waiting for a price ending in `.005`.
- **Quantity is clamped before the wire conversion**, so an int that would
  overflow the 32-bit field cannot. The clamp is why the narrowing conversion is
  safe.
- **An empty cart is a business condition, never an error.** It returns an empty
  list, and the caller decides what emptiness means — checkout answers a conflict
  on an empty snapshot. Turning it into a not-found moves that decision into the
  wrong service.
- **Anti-IDOR, door one: the user id comes from the verified JWT subject, never
  the request body.** Every private handler reads it from the context and returns
  401 when it is absent.
- **Anti-IDOR, door two: every item-scoped statement is scoped by user id**, and
  zero rows affected is a not-found rather than a success. This is what stops a
  valid token from mutating another user's row by guessing an item id.
- **Add-to-cart is an atomic upsert, and re-adding increments.** The conflict
  branch adds to the existing quantity rather than replacing it, and the statement
  is wrapped so the pooler routes it to the primary — a split read/write would
  hit a read-only transaction error on a replica.
- **Clear has two doors sharing one body.** They differ only in where the user id
  comes from and which source they attribute the clear to. The tokenless internal
  door exists so no bearer token has to travel through workflow input and history;
  it is mounted off the gateway and fenced by NetworkPolicy. The two metric
  sources are an operational signal: a vanished internal share means the saga
  clear is broken.
- **`quantity > 0` is enforced in three independent places** — request binding, the
  logic guard, and a `CHECK` constraint. All three stay.
- **The quantity-rejection metric is recorded at the binding layer**, because a
  binding failure never reaches logic. The sniffer counts only that field's
  failures, so other validation errors are not counted, and persistence failures
  are deliberately uncounted so the counter reads as a pure add-versus-reject
  rate.
- **Pooler-safe database settings live in `pkg/dbx`.** One DSN serves the app and
  migrations so both connect identically. The seed path re-asserts simple protocol
  itself because it runs multi-statement files.
- **Graceful-shutdown ordering is load-bearing:** readiness 503 → drain delay →
  HTTP shutdown → gRPC `GracefulStop` → pool close → OTel shutdown last, so
  pending spans, metrics and logs flush.
- **Probe suppression is one contract across logs and traces**, through the same
  skip list; a **failing** probe is still recorded. 4xx logs at warn, 5xx at error
  — an expected business rejection must not read as an infrastructure error.
- **The logged `trace_id` must be the active span's, or absent.** A synthesised id
  looks joinable while joining to nothing. The generated fallback belongs on the
  response header only.

## Repository map

- `cmd/main.go` — wiring, subcommand dispatch, HTTP + gRPC bootstrap, graceful shutdown
- `config/config.go` — env config and validation
- `internal/web/v1/` — HTTP handlers, including the shared clear body and the quantity-error sniffer
- `internal/grpc/v1/` — the `CartService` read surface and the money/quantity conversions
- `internal/logic/v1/` — business rules, sentinel errors, metrics
- `internal/core/` — pool wiring, domain model, repository interface and Postgres implementation
- `db/migrations/` — forward-only golang-migrate SQL, embedded
- `db/seed/` — development-only demo seed, embedded
- `middleware/` — tracing and logging only

## Gotchas

- The issuer owns the JWKS location: `OIDC_ISSUER` (the Keycloak realm) derives
  `<issuer>/protocol/openid-connect/certs`; `OIDC_JWKS_URL` overrides it only where
  the browser-facing issuer is unreachable in-cluster. The retired
  `/auth/v1/public/auth/jwks` paths are gone — do not copy either into config or docs.
- `user_id` is the OIDC token subject: an opaque string, never an integer
  (ADR-042). Code that parses it is a bug.
- Some code comments still name **PgCat**; the pooler in front of this database is
  **PgDog**. The pooler-safe settings are the same either way, but do not treat
  those comments as current topology — the contract owns that.
- `CHANGELOG.md` is stale — its last entry predates the current route shape and
  still describes a scrape endpoint and the wrong pooler. It is not part of this
  repository's documented contract; treat it as history, not reference.

## Contribution workflow

- **Integrate on `dev`.** Branch from `dev`, open the PR into `dev`, and
  squash-merge it once CI is green. `main` only takes release promotions
  ([branching and release](https://github.com/duynhlab/homelab/blob/main/docs/platform/ci-cd/branching-and-release.md)).
  Never push to `dev` or `main` directly.
- **One logical change per PR.** Branch names are `<type>/<short-desc>`
  with a prefix CI accepts: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `perf/`, `test/`, `ci/`, `build/`.
- **Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**
  with the `@commitlint/config-conventional` types: `build`, `chore`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
  The header is `type(scope): description`: an optional scope, a lower-case
  imperative description, no trailing period, at most 72 characters. Mark a
  breaking change with `!` after the type or scope. The body explains what
  and why, wrapped at 72 characters.
- **Author every commit** as
  `duynhne <108656040+duynhne@users.noreply.github.com>` (pass `--author`;
  agent machines default to the bot) and end the message with exactly one
  trailer, `Co-Authored-By: duynhbot <bot@duynh.me>`. No other attribution
  trailer, issue reference or `@`-mention goes in a commit; put issue links
  in the PR description.
- Agents with the [duynhlab plugin](https://github.com/duynhlab/skills)
  follow its `git-pr` skill and Ship runbook for the rest.
