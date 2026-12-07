# cybercheck-marketplace

**What it is.** The product-catalog database schema for an earlier "app store" design for CyberCheck, plus its constraint tests. **What it does.** One PostgreSQL migration creates a `marketplace` schema (publishers, products, versions, releases, and what each version declares), and a shell script checks 15 rules against a real database. **Status: partial / earlier attempt.** There is no service, API or screen. An older note in the repo says this role moved to `store_items` and `store_versions` in `gcr-api-clean`; I could not check that from here.

## Where it fits

Part of the CyberCheck / A NEXT GENT app-store thinking (the VAPPS Store idea): the catalog says what products exist, while installation state, business data and product code live elsewhere (the earlier README names `cybercheck-core` and `cybercheck-data-schema` for the first two; neither is in this repo). Not wired into the Ghost box.

## How it works

`migrations/001_catalog.sql` defines:

- Domains `marketplace.contract_id` (lowercase ids) and `marketplace.semver`.
- Catalog tables: `publishers`, `categories`, `products`, `product_categories`, `product_versions`, `releases`.
- What a version declares: `declared_permissions`, `declared_capabilities` (provides/requires), `declared_events` (emits/subscribes), `declared_surfaces` (dashboard, public, direct-url, settings, onboarding), `declared_bindings` (dataset, read or read-write), `runtime_requirements`, `install_requirements`, `pricing`.
- `product_versions.manifest` stores the whole manifest as jsonb; the `declared_*` tables are meant to be derived from it at publish time (the deriving code is not in this repo).
- A unique partial index `releases_one_current_per_channel` allows one current release per product and channel; a composite foreign key stops a release claiming another product's version.
- Pricing check: `free` must have no amount or currency, priced models must have both.

## What's inside

| Path | Contents |
|---|---|
| `migrations/001_catalog.sql` | the whole schema (about 190 lines) |
| `tests/run_tests.sh` | rebuilds a database named by `TEST_DB` (default `mk_test`), applies migrations, seeds a publisher/product/two versions, runs 15 accept/reject cases |
| `.github/workflows/test.yml` | GitHub Actions: Postgres 16 service, runs the tests on push to `cybercheck-main` and on pull requests |
| `LICENSE` | proprietary, all rights reserved |

## Run / deploy

```bash
createdb mk_test
TEST_DB=mk_test ./tests/run_tests.sh
```
Needs `psql`, `createdb`, `dropdb` and a running PostgreSQL. I did not run it (no Postgres server here). Nothing to deploy. CI reads `PGHOST`, `PGUSER`, `PGPASSWORD` (the workflow sets throwaway values for the test container).

## Last month

No commits to the default branch since 2026-11-07; its last commit is 2026-09-29 (README refreshes). Three side branches got commits after the cutoff, all by CultureReset and not on `cybercheck-main`:
- `docs/product-readme` (2026-11-28): README branch notes refreshed.
- `ci/woodpecker` (2026-12-02): adds `.woodpecker/schema-tests.yaml`, a self-hosted Woodpecker CI pipeline mirroring the GitHub check because GitHub Actions was blocked.
- `docs/repository-readme-overview` (2026-12-07): adds a short "Running the catalog checks" section to the README.

Other branches: `claude/modular-web-app-store-32zh3e` (adds the app manifest schema, 2026-08-29), `claude/new-session-66c2e9` (vendors the Grok Build plugin, 2026-08-26), `claude/repo-code-analysis-y4n1k7`.

## Gaps and risks

- Schema only: no publish code, no API, no UI; the manifest-to-`declared_*` derivation is described but not implemented here.
- The manifest contract the validator relies on is only on another branch.
- Likely superseded by the store tables in `gcr-api-clean` (per the earlier README, unverified here).
- No secrets found. Seed ids in the tests are dummy values.
