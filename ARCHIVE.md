# Portfolio archive — 2026-12-30

Snapshot of the portfolio site at https://zitong724.github.io/zitong-portfolio/ before further major changes.

- Archived on: 2026-12-30
- Source repository: https://github.com/zitong724/zitong-portfolio
- Source commit: `370db5c75576da41f8e184bc71c3c9b0fc771be7`
- `source/`: full source tree of the repository at the commit above
- `site-snapshot/`: exact deployed site files (index.html and all 26 referenced assets), preserving the original `/zitong-portfolio/assets/...` paths

## Preview the deployed snapshot locally

```sh
cd site-snapshot
python3 -m http.server 8000
```

Then open http://localhost:8000/zitong-portfolio/ (or http://localhost:8000/). The asset paths in the original HTML are preserved under `site-snapshot/zitong-portfolio/assets/`.
