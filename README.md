# hipp-main

`hipp.site` 根站主页工程。按主体分两条线（各保留最新一版）：

| 目录 | 主体 | 来源 |
|:---|:---|:---|
| `company/` | **成都智臻善算科技有限公司** | 原 `study/爱宝喜宝/v5`（现网） |
| `studio/` | **爱宝喜宝软件工作室** | 原 `study/爱宝喜宝/v2` |

线上站点：`http://hipp.site/`。现网部署目录为 `company/`（含 `index.html`、`fawai/`、`site-media/`）。

设计与口径说明见 `doc/主页说明.md`。

## 本地预览

```bash
cd company
python3 -m http.server 8080
# 打开 http://127.0.0.1:8080/
```

工作室稿：

```bash
cd studio && python3 -m http.server 8081
```
