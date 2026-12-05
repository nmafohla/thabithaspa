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

- **GitHub Pages**: Served from `main` (`/`) at `https://nmafohla.github.io/thabithaspa/`.
- **cPanel Auto-Deploy**: [`.github/workflows/deploy-cpanel.yml`](.github/workflows/deploy-cpanel.yml) rewrites `/thabithaspa/` paths back to `/` and syncs to cPanel via `rsync` over SSH on every push to `main` (preserving `.htaccess`, `.well-known/`, and `cgi-bin/`).

### Required GitHub Repository Secrets for cPanel

Add these in **GitHub → Settings → Secrets and variables → Actions**:

- `CPANEL_HOST`: cPanel server hostname or IP
- `CPANEL_USER`: cPanel SSH username
- `CPANEL_SSH_KEY`: Private SSH key authorized in cPanel **SSH Access**
- `CPANEL_PORT` *(optional)*: SSH port (defaults to `22`)
- `CPANEL_PATH` *(optional)*: Target web root (defaults to `public_html/`)
