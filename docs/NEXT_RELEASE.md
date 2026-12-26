# MCP server 2.8.1

Release candidate. The connector stays at 1.0.1.

## Release notes

- `get_backup_status` uses the same read as `list_restore_points`. Check both `available` and `points` because a supported service can have no restore points.
- `get_backup_history` lists historical manual Container VPS restore orders. Firecracker backup status and history keep their own tools.
- The local package no longer offers manual backup orders. The hosted catalogue keeps the same tools and scopes. See [CHANGELOG](../CHANGELOG.md).

## Required release checks

- `npm ci`, `npm test` (Node 20 and 22) and `npm run docs:tools:check` pass on the exact commit.
- `python3 scripts/release.py build --component mcp` passes, including **the packed tarball answers through its bin** (`node_modules/.bin/vpsnet-mcp`, `npx --no-install vpsnet-mcp`, `npx -y --package=<tarball> vpsnet-mcp`, `vpsnet-mcp-http`).
- Publish exactly the tarball that check ran on; compare its sha256 with the registry download afterwards.
