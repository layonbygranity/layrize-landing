# layrize.com

The layRize landing page: plain HTML (for search engines and link previews), served by GitHub Pages on layrize.com.

- `index.html`: the page. The 3D brain uses `brain/` (mesh and textures from the app).
- `404.html`: every other path is a layRize ID or app link, so it forwards to `https://app.layrize.com/<path>`.
- `CNAME`: the custom domain. DNS at GoDaddy: four `A` records for `@` to GitHub Pages, `CNAME www` to `layonbygranity.github.io`.
- The app itself is on `app.layrize.com` (layon-mobile-app, Azure Static Web App).
