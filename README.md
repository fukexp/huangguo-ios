# 黄果解析 · iOS 版（PWA）

给 iPhone 用的黄果短剧解析播放端。不是改官方 IPA——源站把播放地址放在服务端 ECDH + AES-GCM 加密通道里下发，改客户端拿不到内容；这个 PWA 在浏览器里复刻了官方前端的 HMAC 签名，直接调解析 Worker，再用 iOS 自带的 HLS 播放器播放，装到主屏幕后就是 App 的形态。

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 整个前端（单文件，无依赖、无构建） |
| `manifest.webmanifest` | PWA 清单（全屏 + 图标） |
| `icon.png` | 主屏幕图标 180×180 |

## 部署（三选一）

1. **GitHub Pages（推荐）**
   - 新建仓库，把本目录 4 个文件传到根目录
   - Settings → Pages → Branch 选 `main` / `/ (root)` → Save
   - 打开 `https://<你的用户名>.github.io/<仓库名>/`
2. **Cloudflare Pages / Vercel**：新建项目，直接上传本目录（纯静态，无需构建命令）
3. **只在本机试**：本目录运行 `python -m http.server 8137`，电脑浏览器访问 `http://127.0.0.1:8137/`
   - 注意：手机用 `http://<电脑IP>:8137` 时浏览器会把 `crypto.subtle` 当不安全上下文，签名不可用，**正式用还是走 1 或 2 的 HTTPS 地址**。

## iPhone 安装

Safari 打开部署后的 https 地址 → 底部 **分享** → **添加到主屏幕** → 确认。桌面图标点开即全屏运行，无地址栏。

## 功能

- 推荐 / AI短剧 / AI漫剧 / AI换脸 / AI魔改 / 热播榜 / 推荐榜 / 潜力榜（分类从 `/api/categories` 动态读）
- 排序：最新更新 / 当前热播 / 独家原创 / 随机推荐，每页 24 条，滚动完点“加载更多”
- 搜索（`/api/search/{关键词}`）
- 详情：封面、评分、标签、简介、选集
- 播放：原生 `<video>` 播 HLS，自动取 `/api/play` 的直连 m3u8；直连失败自动切 `/raw` 代理，也可手动“走代理 / 走直连”
- 上一集 / 下一集、复制 m3u8
- 路由用 hash（`#/d/7460`、`#/p/7460/1`），iOS 返回手势可用

## 技术要点

签名算法（与上游 `app.js` / Worker 校验一致）：

```js
win = Math.floor(Date.now() / 1000 / 300);              // 5 分钟窗口
sig = hex(HMAC_SHA256('hg-dx150-2026-11-w7Qm4pLz', win + '\n' + pathWithQuery));
headers = { 'X-HG-Ts': String(win * 300), 'X-HG-Sig': sig };
```

- 请求头必须与请求路径完全一致（含 query、含 URL 编码后的参数）
- 播放路径：`/api/play?url=` + `encodeURIComponent('https://huangguoai.io/video/{id}/')` + `&ep={集数}`
- 返回里 `url` 是直连 m3u8（带 `auth_key` 签名、AES-128 加密，42 片 240s 左右），`proxy` 是 Worker 的 `/raw` 代理（同样 42 片）；`preferDirect: true` 时优先直连，住宅 IP 拿到的才是完整片源
- iOS Safari 原生支持 HLS，不需要 hls.js
- Worker 反爬：无签名 / 脚本 UA 会 403 `sig:missing`，所以签名必须在页面 JS 里实时算

## 换 Worker / 换密钥

改 `index.html` 顶部三行：

```js
const WORKER = 'https://huangguo-parser.13681235735.workers.dev';
const SECRET = 'hg-dx150-2026-11-w7Qm4pLz';
const SITE   = 'https://huangguoai.io';
```

自己的 Worker 可用 `https://github.com/DRDRDRRDDRDR/huangguo-web` 里 `worker/index.js` 部署（`npx wrangler deploy`）。源站换域名或 Worker 换密钥时这三行要跟着改。

## 排错

| 现象 | 原因 / 处理 |
| --- | --- |
| 加载失败 HTTP 403 | 签名密钥失效，源站/Worker 轮换了密钥，改 `SECRET` |
| 一直“加载中” | 国内直连不到 `*.workers.dev`，给手机挂代理 / 换自建 Worker |
| 播放失败 / 黑屏 | 先点“走代理”；再不行换集重试、换网络（住宅 IP 拿到的 m3u8 最完整） |
| 加到主屏幕后白屏 | 确认是用 https 地址添加的，且不是本机 http 测试地址 |

## 已实测

- 签名请求：`/api/detail/7460`、`/api/search/倔强`、`/api/category/ai-duanju`、`/api/ranks/hot`、`/api/play` 全部 200
- `/api/play` 返回直连 m3u8 = 200、42 个分片、`#EXT-X-KEY:AES-128`；代理 m3u8 = 200、42 分片
- 无签名请求被拦：`{"error":"forbidden","reason":"sig:missing"}`
- 预检 OPTIONS 放行 `X-HG-Ts,X-HG-Sig`

内容与封面均来自源站，本端只做接口适配与播放，不存储任何视频文件。
