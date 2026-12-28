# loosebox.github.io

The website of [Loosebox](https://github.com/loosebox/loosebox), served at <https://loosebox.github.io/>.

One hand-written page, published as it is from `main`: no build step. It has its own repository because
GitHub Pages serves a site at the root address only from a repository with this name, and search engines
take a site's name from the root page.

The images in `assets/` are rendered from `tools/brand/` in the main repository (`tools/brand/render.sh`).

**Changing the address later** (a custom domain): update every `https://loosebox.github.io/` in
`index.html`, `sitemap.xml` and `robots.txt`, then set the domain in the Pages settings. GitHub then
redirects the old address.
