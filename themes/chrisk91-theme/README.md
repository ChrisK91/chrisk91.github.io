# Kardex (chrisk91-theme)

Plain CSS and Hugo templates, no Node, no Tailwind, no build step beyond Hugo itself (extended is not required).

## Front matter

| field | used for |
| --- | --- |
| `title`, `date`, `tags` | everywhere. The first tag becomes the category tab on cards. |
| `summary` | card text and meta description |
| `keypoints` | markdown list shown as the yellow "Key points" card, and as the first entry in the contents rail |
| `outline: false` | hide the contents rail |
| `mastodon` | URL of the Mastodon thread. Shows a "Discuss on Mastodon" stamp, only when set |
| `image`, `imagealt`, `imagecaption` | picture on the start page's hero card (latest post only) |

## Site config

`config.yaml` holds the menu (`menus.main`, `menus.tools`) and `params` (tagline, GitHub, Mastodon, analytics, otherSites).
`data/projects.yaml` holds the "Things I made" shelf. A stamp with an empty `url` is skipped.

## Shortcodes

`code` (lang, filename, hl), `fig` (src, alt, wide), `figgrid` + `gridfig`, `video`, `kbd`, `rawhtml`.

## Light and dark

Follows the system setting; the nav button overrides it and remembers the choice in localStorage.

## Images

Images under `static/images` are also mounted into `assets/images` (see `module.mounts` in `config.yaml`). The `fig`, `gridfig` and
`image` hero partials turn them into WebP at 480, 960 and 1600px inside a `<picture>`, with width and height set. Images outside
`/images/`, GIFs and SVGs are passed through untouched.

## Search

`content/search.md` uses the `search` layout. The index is built by Pagefind after Hugo (see the workflow), so search only works on
the built site, not under `hugo server`. Only pages with `data-pagefind-body` (posts and plain pages) are indexed.

## Read marks

Visiting a post and scrolling through about 60% of it stores its path in `localStorage`; cards and archive rows then show a ring or a tick.
Nothing leaves the browser.
