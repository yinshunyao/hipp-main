# hipp-main v0.1.1

The [hipp.site](http://hipp.site/) homepage now labels the open-source sample tool in Chinese as 样本管理, matching the other product cards. The GitHub repo name `hipp-samples` stays on repository links.

Chinese notes: [doc/发版说明-v0.1.1.md](https://github.com/yinshunyao/hipp-main/blob/v0.1.1/doc/%E5%8F%91%E7%89%88%E8%AF%B4%E6%98%8E-v0.1.1.md)

## Highlights

- **Entry card title** — the first product card changes from `hipp-samples` to 样本管理
- **Hero button** — “了解 hipp-samples” becomes “了解样本管理”
- **Footer and page title** — product links, document title, and description use 样本管理
- **GitHub link keeps the repo name** — the footer repo link still points at `yinshunyao/hipp-samples`

## What’s included

| Path | Role |
|:---|:---|
| `company/index.html` | Live homepage |
| `company/samples/index.html` | `/samples/` promo (unchanged in this release) |
| `company/site-media/` | Styles, wave, and page images |
| `doc/主页说明.md` | Homepage display-name notes |

## Deploy

Copy `company/index.html`, `company/samples/`, and `company/site-media/` to the site root. Do not rsync-delete the whole document root.

## Docs

- README: https://github.com/yinshunyao/hipp-main/blob/v0.1.1/README.md
- Homepage notes: https://github.com/yinshunyao/hipp-main/blob/v0.1.1/doc/%E4%B8%BB%E9%A1%B5%E8%AF%B4%E6%98%8E.md
- Live site: http://hipp.site/
- Samples promo: http://hipp.site/samples/
