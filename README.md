# CineFlux GitHub Pages package

Static storefront files for a GitHub Pages project named `cineflux`.

## Expected address

`https://YOUR-GITHUB-USERNAME.github.io/cineflux/`

The GitHub username determines the address, so replace the placeholder after signing in. This project site is free under GitHub Pages.

## Publish

1. Create a **public** GitHub repository named `cineflux` (Pages on GitHub Free requires a public repository).
2. Upload the contents of this folder to the repository root, including `.github/workflows/pages.yml` and `.nojekyll`.
3. In repository **Settings → Pages**, set the source to **GitHub Actions**.
4. The included workflow publishes the site when its files are pushed to `main`. GitHub shows the final URL under Settings → Pages and in the workflow run.

The website uses the existing CineFlux Cloudflare Worker for product data and checkout. The Worker source in the accompanying CineFlux deploy package includes GitHub Pages CORS support; redeploy that Worker update before expecting checkout from the GitHub Pages address to work. Chapa merchant configuration and approved products are still required for paid orders. The current catalog intentionally contains no live items.

Do not upload product archives, secret keys, `.env` files, or customer/order data into this public repository.
