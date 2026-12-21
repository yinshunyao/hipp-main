# hipp-main v0.1.0

First tagged release of the company site for [hipp.site](http://hipp.site/). Live pages are the `company/` tree: homepage, `/samples/` promo, and `site-media/`.

Chinese notes: [doc/发版说明-v0.1.0.md](https://github.com/yinshunyao/hipp-main/blob/v0.1.0/doc/%E5%8F%91%E7%89%88%E8%AF%B4%E6%98%8E-v0.1.0.md)

## Highlights

- **Company homepage restyle** — deep teal layout, local `company.css` and `wave.svg`; system Song / sans-serif fonts; no Tailwind, Google Fonts, or Font Awesome CDN
- **Hero review card** — public defect samples with sequential detect boxes and crop cards, matching the visual-shelf demo
- **hipp-samples promo** — `/samples/` copy, screenshots, and links aligned with [hipp-samples v0.2.0](https://github.com/yinshunyao/hipp-samples/releases/tag/v0.2.0)
- **Shared chrome** — homepage and samples page use the same stylesheet, nav brand, and footer
- **Studio draft kept** — `studio/` remains the historical workshop page and is not deployed to the site root

## What’s included

| Path | Role |
|:---|:---|
| `company/index.html` | Live homepage |
| `company/samples/index.html` | hipp-samples promo at `/samples/` |
| `company/site-media/` | Styles, wave, and page images |
| `studio/index.html` | Historical studio homepage (not deployed) |
| `doc/主页说明.md` | Copy, layout, and image sources |

## Deploy

Copy `company/index.html`, `company/samples/`, and `company/site-media/` to the site root. Do not rsync-delete the whole document root.

## Docs

- README: https://github.com/yinshunyao/hipp-main/blob/v0.1.0/README.md
- Homepage notes: https://github.com/yinshunyao/hipp-main/blob/v0.1.0/doc/%E4%B8%BB%E9%A1%B5%E8%AF%B4%E6%98%8E.md
- Live site: http://hipp.site/
- Samples promo: http://hipp.site/samples/
