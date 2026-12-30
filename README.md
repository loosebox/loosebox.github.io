# loosebox.github.io

The website of [Loosebox](https://github.com/loosebox/loosebox), served at <https://loosebox.kasunpiyumal.com/>.

One hand-written page, published as it is from `main`: no build step. It has its own repository because
GitHub Pages serves a site at the root address only from a repository with this name, and search engines
take a site's name from the root page.

The images in `assets/` are rendered from `tools/brand/` in the main repository (`tools/brand/render.sh`).

**The address** is set by the `CNAME` file, with a DNS record in Cloudflare.
GitHub redirects <https://loosebox.github.io/> to it.

**Changing it again** (for example to loosebox.dev): update every `https://loosebox.kasunpiyumal.com/` in
`index.html`, `sitemap.xml` and `robots.txt`, change `CNAME`, and redirect the old address with a 301 for good.
