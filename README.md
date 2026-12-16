# Afaq-Prisma-Clients (`dist/py`)

Python Prisma schema distribution branch for the Afaq Platform (`prisma==0.15.0`, `prisma-client-py`).
This branch contains **schema and metadata only** — zero OS-specific Prisma engine binaries are tracked in Git.

## Version

Pinned releases are tagged as `py-vX.Y.Z` (current: `py-v1.0.0`, see `VERSION`).

## Consumer Usage

Fetch `prisma/schema.python.prisma` from a pinned release tag (since this repository is public, it can be fetched directly via raw GitHub URL or `git clone --branch py-v1.0.0 --depth 1`):

```bash
curl -fsSL https://raw.githubusercontent.com/Afaq-Project/Afaq-Prisma-Clients/py-v1.0.0/prisma/schema.python.prisma \
  -o prisma/schema.python.prisma
```

Then install the pinned Python Prisma client and generate the client for your target OS/architecture:

```bash
pip install "prisma==0.15.0"
prisma generate --schema prisma/schema.python.prisma
```
