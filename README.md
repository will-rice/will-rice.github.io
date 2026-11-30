# will-rice.github.io

Personal site for Will Rice, built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template and served by GitHub Pages at https://will-rice.github.io.

## Layout

| Path | Content |
| --- | --- |
| `_config.yml` | Site settings and sidebar profile |
| `_data/navigation.yml` | Top navigation tabs |
| `_pages/about.md` | Home page |
| `_pages/resume.md` | Full resume |
| `_portfolio/` | One file per project, ordered by `order` in front matter |
| `_posts/` | Posts |

## Writing a post

Add `_posts/YYYY-MM-DD-slug.md`:

```markdown
---
title: "Post title"
date: 2026-09-14
tags:
  - speech
---

Post body in Markdown.
```

It appears on the Posts tab at `/posts/YYYY/slug/` after pushing to `main`.

## Preview locally

```bash
docker compose up
```

Then open http://localhost:4000.
