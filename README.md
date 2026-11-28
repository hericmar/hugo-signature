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
defaultContentLanguage: "en"  # en or cs, see Language below
params:
  subtitle: "Software Engineer"
  description: "One or two lines about you."
  projects:
    - title: Example App
      description: manages your examples  # shown after the name, starting lowercase
      url: "https://example.com"  # optional, see Projects below
      years: "2025 – now"  # optional, shown on the Projects page
  maxProjects: 8  # projects on the home page; the Projects page lists all (default 8)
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
    - { identifier: "posts", name: "Posts", pageRef: "/posts", weight: 10 }
    - { identifier: "projects", name: "Projects", pageRef: "/projects", weight: 20 }
    - { identifier: "about", name: "About", pageRef: "/about", weight: 30 }
```

The identifiers `posts`, `projects` and `about` show the theme's text in the site
language (see Language below), and the pages they link to take the same title, so
the header and the page agree. Any other entry shows its `name`, and its page keeps
its own title.

Code blocks are one colour. Hugo colours them with inline styles unless the
site config says otherwise:

```yaml
markup:
  highlight:
    noClasses: false  # for syntax colours, add assets/syntax.css (hugo gen chromastyles)
```

`content/about.md` is a plain page.

Links to other sites open in a new tab: in posts and pages, the header menu,
projects and Elsewhere. A link to your own site (a relative one, or one with the
`baseURL`'s host) and `mailto:` stay in the same tab.

## Projects

A project's `url` decides where its name leads:

- an absolute URL (`https://…`) links as written;
- a relative one is the name of the project's own page: `url: "shelf"` links to
  `content/projects/shelf.md`, which shows its title, `description` and text (the
  build fails if the page is missing);
- with no `url`, the name is plain text.

The theme makes the Projects page, `/projects/`, listing every project; the home
page shows the first `maxProjects` and links to it. For a few lines above the
list, add `content/projects/_index.md`:

```markdown
---
title: "Projects"
---

Things I build in my spare time.
```

## Dark mode

The theme comes in light and dark and follows the visitor's system setting. The
switch at the end of the footer shows the current theme (Light, Dark or Auto) and
moves to the next on a click, with a short fade (none for visitors who ask for
reduced motion); the browser remembers the choice. Without
JavaScript the switch is hidden and the system setting applies.

The colours are six tokens at the top of `assets/style.css`, each with its light
and dark value (`light-dark()`, in browsers since 2024). Syntax colours from
`hugo gen chromastyles` are for one background only, so check them in both themes.

## Language

The theme's own text comes in English and Czech. Pick one with
`defaultContentLanguage` (`en` if not set); it also sets `<html lang>`, link
previews and the month names in dates. A built site has one language, with no
switcher. For a region code in `<html lang>`, add `locale: "cs-CZ"`.

To change a line, put it in your site's `i18n/en.yaml` (or `cs.yaml`); it wins
over the theme's. For another language, copy the theme's `i18n/en.yaml` to your
site's `i18n/<lang>.yaml` and translate it, or Hugo leaves the theme's text empty.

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
- [x] **`lang` from config** — `defaultContentLanguage` in the site config
- [x] **i18n** — English and Czech text and dates, one language per site
- [x] **Accessibility** — skip link, focus states, long URLs wrap, new-tab links and footnote back-links named for screen readers (not yet tried with a real screen reader)
- [x] **`section.html`** — `/posts/` index
- [x] **Dark mode** — follows the system, with a Light / Dark / Auto switch in the footer
