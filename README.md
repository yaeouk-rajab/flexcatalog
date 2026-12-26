# FlexCatalog

A multi-tenant product catalog and inventory API built on ASP.NET Core
(.NET 10) and MongoDB. Portfolio skill-demo focused on .NET + NoSQL:
genuinely different attribute shapes per product category, structural
tenant isolation, faceted search via a MongoDB aggregation pipeline, and
(fed by a real NATS domain-event stream) an independent MongoDB
projection service plus a dedicated Meilisearch full-text search index.

See [`docs/project-memory/brief.md`](docs/project-memory/brief.md) for
what this is and why, and
[`docs/project-memory/decisions/`](docs/project-memory/decisions/) for the
architecture decision records (multi-tenant isolation, schema/indexing,
auth, faceted search).

## Screenshots

![Real API session: health check, login and a faceted product search](docs/screenshots/faceted-search.png)

_A real capture: the built API running against a MongoDB 7 container, driven by `.github/scripts/capture-api-session.sh` from the manual `Screenshots` workflow (`.github/workflows/screenshots.yml`) with the seeded demo tenant. The search response is cut off after the first two products. `categoryType` and `sortBy` are sent as enum numbers (0 = Electronics, 1 = PriceAsc) because the API has no string enum converter._

## Quick start

```bash
export FLEXCATALOG_JWT_SECRET=$(openssl rand -base64 48)
export FLEXCATALOG_MEILI_MASTER_KEY=$(openssl rand -base64 24)
docker compose up --build
```

API at `http://localhost:8080`. Interactive docs at `/scalar` (in
Development, which is docker-compose's default). Demo data (two tenants,
three users, six products) is seeded automatically on first startup --
see [`docs/project-memory/ops.md`](docs/project-memory/ops.md) for
credentials and details.

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin@acme.test","password":"Passw0rd!"}'
```

## Running tests

```bash
dotnet test tests/FlexCatalog.UnitTests/FlexCatalog.UnitTests.csproj
dotnet test tests/FlexCatalog.IntegrationTests/FlexCatalog.IntegrationTests.csproj  # needs Docker
```

## Project layout

```
src/FlexCatalog.Api/              The API (see architecture.md for layering)
src/FlexCatalog.Contracts/        Shared event/search-document contracts
src/FlexCatalog.InventoryProjector/  Independent NATS consumer -> MongoDB read-model
src/FlexCatalog.SearchIndexer/    Independent NATS consumer -> Meilisearch index
tests/FlexCatalog.UnitTests/      No external dependencies
tests/FlexCatalog.IntegrationTests/  Testcontainers + real MongoDB/NATS/Meilisearch
docs/project-memory/              Brief, requirements, architecture, security,
                                   testing, ops, ADRs, risk, backlog, handoff
```

## Docs index

- [Brief](docs/project-memory/brief.md)
- [Requirements](docs/project-memory/requirements.md)
- [Architecture](docs/project-memory/architecture.md)
- [Security](docs/project-memory/security.md)
- [Testing](docs/project-memory/testing.md)
- [Operations](docs/project-memory/ops.md)
- [Decisions / ADRs](docs/project-memory/decisions/)
- [Risk register](docs/project-memory/risk.md)
- [Backlog](docs/project-memory/backlog.md)
- [Handoff](docs/project-memory/handoff.md)
- [Release notes](docs/project-memory/release-notes.md)
- [Retirement plan](docs/project-memory/retirement-plan.md)

## Releasing

After CI has passed for a commit on `main`, push a tag `vX.Y.Z` (or
`vX.Y.Z-rc.1`) on it. The release builds the API image, smoke tests it
against MongoDB (`.github/scripts/smoke-test.sh`), publishes that same image
to `ghcr.io/yaeouk-rajab/flexcatalog` and creates a GitHub Release with the image
digest, an SBOM and build provenance. An existing version is never overwritten.
The InventoryProjector and SearchIndexer images are not published, and the
smoke test does not exercise NATS or Meilisearch.

The steps are in a shared workflow,
[release-workflows](https://github.com/yaeouk-rajab/release-workflows), pinned
to a commit in `.github/workflows/release.yml`.

The shared workflow signs the image, so verify with it as the signer:

```bash
gh attestation verify oci://ghcr.io/yaeouk-rajab/flexcatalog@<digest> \
  --repo yaeouk-rajab/flexcatalog --signer-repo yaeouk-rajab/release-workflows
```

## License

[MIT](LICENSE)
