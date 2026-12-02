# Namingo.com

The Namingo website: one static page, no build step. It runs on GitHub Pages as is.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The whole page: all copy and structure |
| `css/style.css` | All styling. Colors and spacing are variables at the top |
| `assets/img/` | Wordmark, headshots, the letters photo, favicon and the social share image |
| `assets/logos/` | The 35 name logos |
| `assets/fonts/` | Archivo, self-hosted (SIL Open Font License, see `LICENSE.txt`) |
| `404.html` | Page shown for a wrong address |
| `robots.txt`, `sitemap.xml` | For search engines |
| `.nojekyll` | Tells GitHub Pages to serve the files untouched |

## Common edits

- **Copy:** edit the text in `index.html`.
- **Accent color:** change `--accent` at the top of `css/style.css`.
- **Featured logos:** the first `<ul class="logo-grid">` in `index.html` holds the 14 shown by default. The second one, `id="more-names"`, holds the rest. Move an `<li>` between them to change which are featured. Keep the first list at 14 (or 7, or 21) so the rows stay even.
- **Adding a logo:** put a 500 px wide image in `assets/logos/` and add an `<li>` for it. Update the number in the "Show all 35 names" button text, which appears twice in `index.html`.

## Publishing on GitHub Pages

1. Push these files to the root of the repository's `main` branch.
2. In the repository, open Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<account>.github.io/<repository>/` within a minute or two. Check it there before touching the domain.

## Moving namingo.com over

Do this only once the GitHub version looks right. Until the DNS changes, namingo.com keeps serving the Squarespace site.

1. In Settings, Pages, enter `www.namingo.com` as the custom domain. This adds a `CNAME` file to the repository.
2. At the DNS provider for namingo.com, set:
   - `www` as a CNAME record pointing to `<account>.github.io`
   - the apex (`namingo.com`) as four A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. **Leave the MX records and any other mail records exactly as they are.** They are what keep info@namingo.com working.
4. Back in Settings, Pages, tick "Enforce HTTPS" once the certificate is issued. With both records in place, GitHub redirects `namingo.com` to `www.namingo.com` on its own.
5. Keep the Squarespace subscription until the new site has been live on the domain for a few days. If the domain itself is registered through Squarespace, it stays registered there (or can be transferred) and still renews yearly. Only the hosting becomes free.

GitHub's own instructions, in case the record values change:
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
