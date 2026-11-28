# Signature

A minimal Hugo theme: a heading, a few sections, and a list of posts.

![](images/screenshot.png)

## Use

Copy the theme into you Hugo project (`themes/signature` directory)
and enable it in your site config:

```yaml
theme: "signature"
```

## Configure

The home page is driven entirely by site params:

```yaml
title: "Your Name"  # the display name
locale: "en"        # the page language, for <html lang> and link previews
params:
  subtitle: "Software Engineer"
  description: "One or two lines about you."
  projects:
    - title: Example App
      description: manages your examples  # shown after the name, starting lowercase
      url: "https://example.com"
      years: "2025 – now"  # optional, shown on the Projects page
  maxProjects: 8  # projects on the home page when there is a Projects page (default 8)
  maxPosts: 8     # posts on the home page (default 8)
  rss: true       # link the posts feed: for feed readers, and RSS in Elsewhere (default true)
  elsewhere:
    - title: "github.com/you"
      url: "https://github.com/you"
    - title: "you@example.com"
      url: "mailto:you@example.com"
```

The header nav is the `main` menu:

```yaml
menus:
  main:
    - { name: "Posts", pageRef: "/posts", weight: 10 }
    - { name: "Projects", pageRef: "/projects", weight: 20 }
    - { name: "About", pageRef: "/about", weight: 30 }
```

Code blocks are one colour. Hugo colours them with inline styles unless the
site config says otherwise:

```yaml
markup:
  highlight:
    noClasses: false  # for syntax colours, add assets/syntax.css (hugo gen chromastyles)
```

`content/about.md` is a plain page. For a Projects page, create
`content/projects.md` containing `{{</* projects */>}}`; the home page then
shows the first `maxProjects` and links to it.

## Posts

Drop Markdown files in `content/posts/`. They appear in the home-page list,
in the `/posts/` archive (its title and intro come from `content/posts/_index.md`) and each
renders as its own post page.

```markdown
---
title: "Why we moved off Kubernetes"
date: 2026-03-14
---

Body text, headings, lists, and code blocks all supported.
```

A photo post is a normal post. Make it a folder, `content/posts/<name>/index.md`,
with the photos next to it, and refer to them by file name. A single photo is a
plain `figure`; photos side by side go in a gallery (two per row on phones):

```markdown
{{</* gallery */>}}
{{</* figure src="letna.jpg" caption="Letná" */>}}
{{</* figure src="vinohrady.jpg" caption="Vinohrady" */>}}
{{</* /gallery */>}}
```

A short aside can go in the margin as a sidenote, level with the line that refers
to it (under that line on narrower screens). Sidenotes are lettered a, b… so they
don't mix with footnote numbers:

```markdown
Some remark.{{</* sidenote */>}}A short aside, *Markdown* works here.{{</* /sidenote */>}} More text.
```

Hugo writes the posts to an RSS feed, `/posts/index.xml`. The theme links it
from every page, so feed readers find it from the site address, and ends Elsewhere on
the home page with an RSS link, so that section shows even with no other links.
Set `rss: false` to leave both links out.

Every page gets a description, a canonical URL and link previews (Hugo's own
Open Graph, Twitter card and schema.org partials). The description comes from the
page's `description` front matter, else its summary; the home page uses
`params.description`. For a preview image, set `images` in front matter or in site
params. The theme's favicon is a plain black square; put your own
`static/favicon.svg` in the site to replace it.

Preview locally with `hugo server` (add `-D` to include drafts).

## Roadmap

- [x] **SEO meta** — description, Open Graph / Twitter cards, canonical URL, favicon
- [ ] **Structured data** — JSON-LD `Person` (home) and `BlogPosting` (posts); schema.org meta tags are in
- [x] **RSS autodiscovery** — the posts feed is linked from every page
- [x] **`lang` from config** — `locale` in the site config
- [ ] **i18n** — UI strings into `i18n/`, localised dates, `hreflang`
- [ ] **Accessibility** — a11y pass (skip link and focus states are done)
- [x] **`section.html`** — `/posts/` index
- [ ] **Post extras** — table of contents, pagination
- [ ] **Dark mode** — a second `:root` under `prefers-color-scheme`
