# vaimos.net — temporary holding page

One self-contained `index.html`. No build step, no folders, no local assets — the logo is
inlined as SVG and the favicon is a data URI, so there is nothing to break.

## Deploying to GitHub Pages

Copy `index.html` to the root of the repo that Pages serves, commit, push. That's it.

```bash
cp index.html /path/to/your-pages-repo/index.html
cd /path/to/your-pages-repo
git add index.html && git commit -m "Temporary holding page" && git push
```

`.nojekyll` is included so Pages serves the files as-is and never runs Jekyll over them.

### Why there are no `/assets/` paths

A GitHub Pages **project** site is served from `https://user.github.io/repo-name/`, so an
absolute path like `/assets/css/site.css` resolves to `user.github.io/assets/...` and 404s.
Everything here is in one file, so it works the same on a project site, a user site, and a
custom domain.

## Before you push — the old site is still there

The full site in `vaimos-site/` has `/he/`, `/en/`, `sitemap.xml` and `robots.txt`. Replacing
the root `index.html` stops *linking* to them, but it does not remove them:

- `vaimos.net/he/` and `vaimos.net/en/` stay reachable to anyone with the link, and to Google.
- `sitemap.xml` still lists all four pages, which actively invites Google to index them.

If you don't want the half-finished site findable while this placeholder is up, do one of:

1. Move `he/`, `en/`, `sitemap.xml` out of the published branch, or
2. Keep them but strip `sitemap.xml` down to just `https://vaimos.net/`, and add
   `<meta name="robots" content="noindex">` to the `<head>` of each old page.

Option 1 is cleaner. Nothing is lost — the files stay in git history and in the zip.

## Custom domain

If `vaimos.net` already points at GitHub Pages, nothing changes. If you're pointing it for
the first time, add a file called `CNAME` at the repo root containing one line:

```
vaimos.net
```

and set the A / CNAME records at your DNS provider to GitHub's. Don't add that file unless
you're actually switching the domain over — a wrong `CNAME` takes the site offline.

## Editing

| What | Where |
|---|---|
| Phone number | appears as `+972559724483` in `tel:` and `wa.me` links, and `055-972-4483` as visible text — change both |
| Colours | the `:root` block: `--neon` is the accent, `--brand-gold` is the rule under the header |
| The "האתר בבנייה" line | the `<h1>` in `<section class="notice">` |
| The sentence under it | the `<p>` right after that `<h1>` — delete it if you want the mockup exactly |

### One CSS trap worth knowing

In CSS maths, `+` and `-` **need spaces around them**. `clamp(2rem,1.3rem+2.9vw,3.5rem)` is
invalid and the browser silently drops the whole declaration — the text just renders at the
inherited size with no error anywhere. Write `clamp(2rem, 1.3rem + 2.9vw, 3.5rem)`.

The hero subtitle is sized in `cqi` (container query units) rather than `vw`, so it scales
off its own column and can never wrap. The `vw` value above it is the fallback.

## Deliberate differences from the mockup

- **Buttons grow on phones.** The mockup's pills are about 32px tall. Most visits here will be
  QR scans on a phone, where that's too small to hit reliably, so they get bigger below 860px.
- **"בבנייה"** uses the full spelling rather than "בבניה". Both are acceptable; this matches
  the full-spelling convention already used on the flyer and the main site.
- **A line of supporting text** sits under the heading, and a footer line carries the licence
  and business numbers. Delete either if you want the mockup exactly.

## Not included

- No accessibility statement, as agreed. The page itself is fine on contrast, real text,
  keyboard focus and `lang`/`dir`, so putting one back later is cheap.
- No `og:image`. Links shared on WhatsApp will show the title and description but no picture.
  If you want one, it has to be a real file at an absolute URL.
