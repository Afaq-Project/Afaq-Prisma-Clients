# Afaq-Prisma-Clients (`dist/ts`)

TypeScript / Node.js Prisma schema distribution branch for the Afaq Platform (`prisma@6.19.2`, `@prisma/client@6.19.2`).
This branch contains **schema and metadata only** — zero OS-specific Prisma engine binaries are tracked in Git.

## Version

Pinned releases are tagged as `ts-vX.Y.Z` (current: `ts-v1.0.0`, see `VERSION`).

## Consumer Usage (`Afaq-Back-End`)

Fetch `prisma/schema.prisma` from a pinned release tag (since this repository is public, it can be fetched directly via raw GitHub URL or `git clone --branch ts-v1.0.0 --depth 1`):

```bash
curl -fsSL https://raw.githubusercontent.com/Afaq-Project/Afaq-Prisma-Clients/ts-v1.0.0/prisma/schema.prisma \
  -o prisma/schema.prisma
```

Then generate the TypeScript Prisma client for your target OS/architecture using the pinned Prisma CLI version:

```bash
npx prisma@6.19.2 generate --schema prisma/schema.prisma
```
