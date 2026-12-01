<p align="center">
  <a href="https://chaosbit.dev"><img src="public/chaosbit-logo.gif" alt="chaosbit" width="720"></a>
</p>

# chaosbit.dev

[![License: all rights reserved](https://img.shields.io/badge/license-all%20rights%20reserved-10B981)](#license)
[![Site](https://img.shields.io/website?url=https%3A%2F%2Fchaosbit.dev&label=chaosbit.dev)](https://chaosbit.dev)
[![Astro](https://img.shields.io/github/package-json/dependency-version/chaosbit-dev/chaosbit.dev/astro?branch=main)](package.json)
[![Last commit](https://img.shields.io/github/last-commit/chaosbit-dev/chaosbit.dev/main?label=last%20commit)](https://github.com/chaosbit-dev/chaosbit.dev/commits/main)

```console
$ cat README.md
```

The source for **[chaosbit.dev](https://chaosbit.dev)**: a landing page for the
open-source projects under [chaosbit-dev](https://github.com/chaosbit-dev), a blog, and an
about page.

It's a static [Astro](https://astro.build) site with no CMS and no database. Vercel builds
it on every push.

The blog was retired in November 2026 and came back in December 2026, at `/blog` with an
RSS feed at `/rss.xml`.

## Run it locally

You need Node `>=22.23.4` (Astro 7.4's floor; Vercel builds on 24.x, set in the project settings) and npm.

```sh
npm install
npm run dev        # http://localhost:4321, hot reload
```

| Command                | What it does                                   |
| :--------------------- | :--------------------------------------------- |
| `npm run dev`          | Dev server on `localhost:4321`                 |
| `npm run build`        | Production build to `./dist/`                  |
| `npm run preview`      | Serve the production build locally             |
| `npm run astro -- ...` | Any Astro CLI command (`astro add`, `astro info`) |

Run `npm run build` before you push, so a broken page fails here before it fails on Vercel.

## Layout

```text
src/
├── data/projects.ts  # project cards on the landing page (hand-maintained)
├── consts.ts         # site title, tagline and blog description
├── content/blog/     # the posts, one Markdown file each
├── content.config.ts # the post frontmatter schema
├── layouts/          # the blog post layout
├── pages/            # routes: /, /about, /blog, /blog/<slug>, /rss.xml
├── components/       # header, footer, <head> tags
└── styles/global.css # dark theme, accent #10B981
public/               # served as-is: logo, favicon, OG image, fonts, security.txt,
                      # and a few standalone static pages
```

## Add a project

Add an entry to `PROJECTS` in `src/data/projects.ts` when its repo goes public. Each one
is a card on the home page: name, repo URL, a one-line summary and a few tags.

## Write a post

Add `src/content/blog/<slug>.md` with `title`, `description` and `pubDate` in its
frontmatter (`updatedDate` and `heroImage` are optional). The slug is the URL:
`/blog/<slug>/`. The home page shows the three newest posts.

## Deploy

Vercel's GitHub integration does it. There is no workflow in this repo and nothing to
run by hand.

- **Push or merge to `main`**: production build, live at chaosbit.dev.
- **Push any other branch or open a PR**: preview deployment. On a PR, the Vercel bot
  comments the preview URL.

DNS is on Cloudflare and points at Vercel.

## License

There is no license file, so nothing here is licensed for reuse: the site and its
content are © Brandon Luttrell, all rights
reserved (as the site footer says). The projects linked from the site carry their own
licenses in their own repos.

The theme started life as Astro's MIT-licensed blog template, which is based on
[Bear Blog](https://github.com/HermanMartinus/bearblog/). Code that came from that
template stays under its MIT license.
