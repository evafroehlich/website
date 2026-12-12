# eva-ernst.me

The personal portfolio and blog of Eva-Christin Ernst, built with [Jekyll](https://jekyllrb.com/) (a static site generator) and hosted on Vercel.

## Run it locally

You need Ruby and Bundler.

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. The site rebuilds when you save a file.

## How it is deployed

- Every push to `master` goes live on Vercel automatically.
- Every pull request gets its own preview link from Vercel. Check the change there before merging.
- A GitHub check builds the site on every pull request and on `master`, so a broken build shows up before it can go live.
- `vercel.json` holds the security headers and caching rules.

## Where to edit

- Pages: `index.html`, `about.md`, `projects.md`, `contact.md`, `cv-en.md`, `cv-de.md`, `legal.md`.
- Blog posts: `_posts/`.
- Page structure (head, header, footer): `_layouts/` and `_includes/`.
- Styling: `css/main.css`, one plain CSS file that visitors receive as-is (no build step). Colors and fonts live in its `:root` block (light) and `[data-theme=dark]` block (dark) at the top.
- Font files: `assets/fonts/`, declared in the Fonts section of `css/main.css`.
- Images: `img/`.
- Site title, description and plugins: `_config.yml`.
