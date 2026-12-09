# dsh-market-index

Mirror of the **dshfind** DeepSeek Harness plugin index, republished through GitHub Pages so DSH can fetch a
6.5 MB JSON over a fast route.

- Index (feed this to DSH's *Discover* → *Add index source*):
  `https://zhaoyizai.github.io/dsh-market-index/dsh-index.json`
- Upstream source: `https://api.dshfind.com/market/dsh-index.json`
- Format: `format: 1` — the index format used by `@deepseek-ai/dsh-plugin-market-index`

## How it stays fresh

`.github/workflows/sync.yml` runs every 30 minutes and on demand:

1. Downloads the upstream index (with retries).
2. Validates it is `format: 1` with a non-empty `plugins` array.
3. Skips the publish when the SHA-256 matches what is already live.
4. Otherwise force-pushes a single-commit `gh-pages` branch, so this repository never accumulates history.

## Attribution

All plugin metadata is produced and owned by dshfind.com. This repository is an unaffiliated transport mirror:
it only re-serves the upstream file faster. Remove it if the upstream owner objects.

## Layout

| Branch | Contents |
| --- | --- |
| `main` | this README and the sync workflow |
| `gh-pages` | `dsh-index.json`, `index.sha256` (replaced on every change) |
