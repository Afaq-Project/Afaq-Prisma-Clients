# Afaq-Prisma-Clients

Central distribution repository for Afaq Platform Prisma schemas and generated client contracts, projected from `Afaq-Database-service`.

## Distribution Contract

This repository distributes **schema and code artifacts only** — **zero OS-specific Prisma engine binaries** are tracked in Git. Consumers generate and bind the platform-appropriate Prisma engine at build or install time.

| Target Runtime | Branch | Tag Format | Pinned Prisma Version |
| --- | --- | --- | --- |
| **Python** (`Afaq-AI-Service`, etc.) | `dist/py` | `py-vX.Y.Z` | `prisma==0.15.0` (`prisma-client-py`) |
| **TypeScript / Node.js** | `dist/ts` | `ts-vX.Y.Z` | `prisma@6.19.2` |

## Usage

### Python Consumers (`dist/py`)

Fetch `prisma/schema.python.prisma` from a pinned tag (for example `py-v1.0.0`) and generate the client during image build or environment setup:

```bash
pip install "prisma==0.15.0"
prisma generate --schema prisma/schema.python.prisma
```

### TypeScript Consumers (`dist/ts`)

Fetch `prisma/schema.prisma` from a pinned tag (for example `ts-v1.0.0`) and generate or validate with:

```bash
npx prisma@6.19.2 generate --schema prisma/schema.prisma
```

## CI Validation

Every push and pull request targeting `main`, `dist/py`, or `dist/ts` runs `.github/workflows/validate-clients.yml`, which verifies:

1. No forbidden OS engine binaries (`*.node`, `*query-engine*`, `*schema-engine*`) or tracked files larger than 5 MB exist in Git.
2. When `prisma/schema.python.prisma` is present, `prisma==0.15.0` generates the Python client and imports `Prisma` along with core scraping/auth models.
3. When `prisma/schema.prisma` is present, `npx prisma@6.19.2 validate` passes cleanly.
