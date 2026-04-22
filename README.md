# OLMo 3 dependency graph viz

Static-HTML visualization of `graph.json` using Cytoscape.js. No build step,
no dependencies beyond CDN-hosted libraries, works on any static host
(GitHub Pages, Netlify, plain S3, local file server).

## Files

- `index.html` — the app (layout, filters, detail panel).
- `graph.json` — the human-annotated artifact-dependency graph
  (synced from `../olmo3_32b_human_labels.json`).

## Test locally

From this directory, run a static server so `fetch('graph.json')` works
(opening `index.html` via `file://` is blocked by browser CORS):

```bash
cd viz
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

Assuming you'll host this in its own repo:

1. `git init` inside `viz/` (or put `viz/` as a subdirectory of a larger repo).
2. Push to GitHub.
3. In the repo's **Settings → Pages**:
   - Source: `main` branch, `/` (root) — if the repo is `viz/`-only.
   - Or: `main` branch, `/docs` — if you put these files in a `docs/` folder.
4. Wait ~30s and your page is live at
   `https://<user>.github.io/<repo-name>/`.

If you want the graph data refreshed: re-copy `olmo3_32b_human_labels.json`
over `graph.json` and push.

## Features

- **Force / DAG / tree / circle / concentric layouts** — pick from the sidebar dropdown.
- **Subject node** (`allenai/olmo-3-1125-32b`) is highlighted with a gold border and larger size.
- **Color legend** in the sidebar: blue = model, orange = dataset; edges coloured per relation_type with 5 conceptual groups.
- **Filter by type** — toggle node types and relation_types on/off.
- **Search** — filter by name, alias, or canonical_id.
- **Click node** → highlights neighborhood, details panel shows metadata + incoming/outgoing edges with relation pills.
- **Click edge** → highlights subject + object, details panel shows description and clickable evidence sources.
- **Reset / Fit** buttons to restore view.

## Dependencies (CDN-loaded)

- [Cytoscape.js 3.30.2](https://cdn.jsdelivr.net/npm/cytoscape@3.30.2/)
- `cose-bilkent` layout extension (force-directed)
- `dagre` layout extension (DAG)

All served from `cdn.jsdelivr.net`. If you need an offline build, vendor
these files into `viz/vendor/` and update the `<script src=...>` tags.
