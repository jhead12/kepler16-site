# Kepler-16 website

Public site for [getkepler16.com](https://getkepler16.com), served by GitHub Pages from
this repository's `main` branch (root). Files here are public.

    index.html     the landing page
    app-icon.png   favicon and social image
    demo.html      the free browser demo of the app (built in kepler16-web-demo, then copied here)
    demo-kit.html  an example of the sample page the app saves with a kit
    CNAME          the custom domain (getkepler16.com)
    .nojekyll      serve the files as they are; no Jekyll build
    404.html       sends unknown paths back to the landing page
    robots.txt     allow indexing, point at the sitemap
    sitemap.xml    one URL

## Rules

- **No installers in this repository.** Anyone can download a file in a public repo.
  Deliver the Mac build through ThriveCart after payment, never from this site.
- **No customer data, no secrets.** Everything here is world-readable and mirrored by GitHub.
- Keep the Buy button truthful: while checkout is off it says "Coming soon for Mac".
  Point it at the ThriveCart checkout link once that product exists.

## Deploying

Push to `main`. GitHub Pages rebuilds in about a minute. Check
`gh api repos/jhead12/kepler16-site/pages`.

## DNS (Namecheap, Advanced DNS for getkepler16.com)

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | jhead12.github.io |

Remove Namecheap's parking records first. HTTPS is issued by GitHub once the records
resolve; then tick **Enforce HTTPS** in the repo's Pages settings.
