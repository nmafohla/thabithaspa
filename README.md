# Thabitha Wellness Spa Website

Static website for **Thabitha Wellness Spa** (`https://nmafohla.github.io/thabithaspa/`).

## Architecture

- Static pre-built Vite + React + Wouter single-page application (`index.html`, `assets/`).
- Configured for GitHub Pages subpath hosting under `/thabithaspa/` with `404.html` SPA fallback and `.nojekyll`.

## Local Preview

Serve the directory with any static HTTP server (note: paths are prefixed for `/thabithaspa/`):

```bash
python3 -m http.server 4173
```

## Deployment

- **GitHub Pages (`main` branch)**: Served from `main` (`/`) at `https://nmafohla.github.io/thabithaspa/`.
- **cPanel (`cpanel` branch)**: Uses root `/` asset paths and `.cpanel.yml` to deploy into `/home/hakilico/thabithaspa.co.za` via **cPanel Git™ Version Control**.
