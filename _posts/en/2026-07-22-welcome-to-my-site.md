---
layout: post
title: "Welcome to My Site"
date: 2026-07-22 10:00:00 -0300
lang: en
description: "What this site is for, and a technical overview of how it works: Jekyll, Liquid, front-matter, GitHub Pages, and the full build pipeline."
topics:
  - meta
  - jekyll
  - static-sites
---

Welcome to my personal site built with **Jekyll** and hosted on **GitHub Pages**.

## Purpose of This Site

The notes published here are a personal archive — a place to store ideas, explanations, and references I want to be able to revisit. The topics are open-ended: technology, software engineering, logic, personal experiences, or anything else I find worth coming back to from time to time.

This is not a blog in the traditional sense. Notes may be short or long, polished or rough. The goal is accessibility over presentation: having the information somewhere I can find it again.

## How This Site Works

Understanding the codebase requires some familiarity with Jekyll and its ecosystem. Here is a focused breakdown of the key concepts.

### Jekyll

[Jekyll](https://jekyllrb.com/) is a **static site generator** written in Ruby. It reads a folder of Markdown files, HTML templates, and configuration, and outputs a complete static website — no database, no server-side logic at runtime.

The build command is:
```bash
bundle exec jekyll build
```
The output lands in `_site/`, which is what gets deployed.

### Front-Matter

Every post and page starts with a YAML block delimited by `---`. Jekyll reads this metadata and makes it available as page variables.

```yaml
---
layout: post
title: "My Note Title"
date: 2026-07-22 10:00:00 -0300
lang: en
topics:
  - technology
  - logic
---
```

Key fields used in this site:

| Field | Purpose |
|---|---|
| `layout` | Which HTML template to wrap this content in |
| `title` | The post title, rendered in the `<h1>` and `<title>` tags |
| `date` | Publication date, used for sorting and display |
| `lang` | Language code (`en` / `es`), used for bilingual filtering |
| `topics` | Array of topic slugs, rendered as pills and used to generate topic index pages |
| `description` | Short summary shown on the `/writing/` listing page |
| `related_notes` | Array of post slugs rendered as a "Related Notes" list at the bottom of the post |
| `recommended` | Array of post slugs rendered as a "Recommended" list at the bottom of the post |

<br>
### Layouts and the `_layouts/` Folder

Layouts are HTML templates stored in `_layouts/`. They form an inheritance chain:

```
default.html         ← base HTML shell (head, header, footer)
  └── home.html      ← homepage: bio + topics cloud + post list
  └── page.html      ← generic page (About)
  └── writing.html   ← /writing/ archive: post cards
  └── post.html      ← individual notes: title, meta, body, related notes
  └── topic.html     ← per-topic index pages (auto-generated)
```

A layout declares its own parent with `layout: <name>` in its own front-matter. `{% raw %}{{ content }}{% endraw %}` is where the child content is injected.

### Liquid Templating

Jekyll uses [Liquid](https://shopify.github.io/liquid/){: .external-link target="_blank" rel="noopener noreferrer"} as its template language. It runs at build time, not in the browser.

{% raw %}
```liquid
{% for post in site.posts %}
  <a href="{{ post.url }}">{{ post.title }}</a>
{% endfor %}
```

Key constructs:

- `{{ variable }}` — output a value
- `{% tag %}` — logic: `for`, `if`, `assign`, `include`
- `site.*` — global site data (`site.posts`, `site.navigation`, `site.data`)
- `page.*` — current page front-matter (`page.title`, `page.lang`, `page.topics`)
{% endraw %}

### The `_data/` Folder

YAML files in `_data/` are accessible as `site.data.<filename>`. This site uses `_data/translations.yml` to store all UI strings in English and Spanish, enabling the language toggle without duplicating layouts.

### The `_plugins/` Folder

The file `_plugins/topic_generator.rb` is a custom Ruby Jekyll generator. It runs at build time, reads the `topics` array from every post, and dynamically creates one `/topics/<slug>/index.html` page per unique topic. This is why no topic pages need to be manually maintained.

### GitHub Pages & Deployment

The site is deployed via a GitHub Actions workflow (`.github/workflows/deploy.yml`). On every push to `main`, the workflow:

1. Checks out the repository.
2. Installs Ruby and runs `bundle exec jekyll build`.
3. Uploads the `_site/` folder as a GitHub Pages artifact.
4. Deploys it to `https://lgcallejask.github.io`.

The `Gemfile` pins the dependencies — Jekyll itself (`~> 4.3`) and the `jekyll-relative-links` plugin, which allows Markdown files to link to each other by filename rather than by full URL.
