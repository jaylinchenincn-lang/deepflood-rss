# DeepFlood RSS 镜像

把 <https://www.deepflood.com/rss.xml> 通过 **GitHub Actions 定时抓取 + GitHub Pages 静态托管** 变成可直接订阅的 RSS 地址，不依赖 Serv00 / 自建服务器 / Cloudflare Worker。

## 订阅地址

```
https://jaylinchenincn-lang.github.io/deepflood-rss/rss.xml
```

首页（含复制按钮）：<https://jaylinchenincn-lang.github.io/deepflood-rss/>

## 工作方式

- `.github/workflows/sync-rss.yml` 每 15 分钟运行一次（也支持在 Actions 页手动触发）。
- 用桌面 Chrome 的 User-Agent + RSS Accept 头抓取源站；校验 HTTP 200、XML 格式和 `<channel>` 后才覆盖 `rss.xml`，失败则保留上一次成功的版本。
- 抓取成功后自动提交 `rss.xml` 到仓库，并部署 `public/` 到 GitHub Pages。
- 每次提交都保持仓库活跃，避免 GitHub 因 60 天无活动停掉定时任务。

## 文件说明

| 路径 | 作用 |
| --- | --- |
| `.github/workflows/sync-rss.yml` | 抓取、校验、提交、部署 |
| `site/index.html` | 首页模板，部署时注入最近抓取时间 |
| `rss.xml` | 上一次成功抓取的 RSS 副本 |

## 想改源或改频率

- 换源：改 `sync-rss.yml` 中 `curl` 的 URL。
- 改频率：改 `cron`。GitHub 免费版最小间隔 5 分钟，但定时任务经常延迟，15 分钟较稳。
