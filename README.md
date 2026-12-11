# homepage

Static landing page for private tailnet services and public `thadhughes.xyz` sites.

## Deploy

GitHub Pages serves the **`/docs` folder on `main`**:

1. Push to `main`.
2. In the GitHub repo: Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, Folder: **/docs**.
3. Add the custom domain `home.thadhughes.xyz` in the Pages settings (and the corresponding DNS record at the registrar).

No build step, no Jekyll — `docs/.nojekyll` is present so GitHub publishes the files verbatim.

## Editing

- `docs/index.html` — all links and copy.
- `docs/style.css` — styling.

Tailnet links are intentionally grouped separately from public links and labelled "private" — they only resolve on the `tail74ca53.ts.net` tailnet.

The old `*.thadhughes.xyz` service subdomains (`audio`, `git`, `cloud`, etc.) were retired during the Tailscale migration and are deliberately not linked here.
