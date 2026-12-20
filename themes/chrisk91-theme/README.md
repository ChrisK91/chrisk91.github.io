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
