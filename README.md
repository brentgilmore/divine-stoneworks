# Divine Stoneworks AI — Demo

Front-end-only prototype of an AI workspace for Divine Stoneworks, a Massachusetts-based natural-stone fabricator. Single static HTML file — no build step.

## Workflows

- **Permit Watcher** — scans Massachusetts municipal permit portals, auto-applies *Building · Residential* filters, pulls attached blueprints + contact emails from each filing's PDF, and flags fits for countertops, vanities, or surrounds.
- **Customer Outreach** — drafts warm, mail-merged outreach for new homeowners and check-ins for existing customers, with one-click copy-to-clipboard.
- **Proposals + Visualizer** — turns voice notes, designer specs, or blueprints into priced stone proposals, with a live slab visualizer and stage tracking (Permit filed → Installed).
- **Blueprint → Kitchen Quote** — drop a kitchen blueprint, get the countertops + backsplash priced in your chosen stone.

## Stack

- Single `index.html` with inline Tailwind (CDN), Fraunces / Inter / JetBrains Mono via Google Fonts.
- One local asset: `dsw-logo.svg`.
- No backend — everything is scripted animation.

## Run locally

Open `index.html` directly in a browser, or serve via any static server:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```
