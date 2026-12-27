# KVideo · 视频聚合播放器

简体中文 · [English](README.en.md)

![KVideo](public/icon.png)

KVideo 是基于 Next.js 16、React 19、Tailwind CSS 4 与 Zustand 的自托管视频目录、搜索和播放器，采用 Liquid Glass 界面。它不是影片库，也不提供影片版权或访问许可。仅添加、播放及缓存自己拥有或明确获得授权的内容；遵守来源的使用条款、地域和访问限制。

上游：[KuekHaoYang/KVideo](https://github.com/KuekHaoYang/KVideo) · 社区分支：[sky06walker/KVideo](https://github.com/sky06walker/KVideo) · 原 README 记录的演示：[Pages](https://kvideo.pages.dev/) / [Vercel](https://kvideo.vercel.app/)（第三方站点的当前可用性不保证）。

## 快速开始

建议 Node.js 22（与 Dockerfile 一致）及 npm。

```bash
git clone https://github.com/NornsInteractive/KVideo.git
cd KVideo
npm ci
npm run dev
```

打开 http://localhost:3000，进入设置，添加你已获授权的视频 API 或订阅配置，在搜索页查找内容并进入播放页。播放器支持 HLS、进度、音量、倍速和全屏等；观看历史和进度用于续播。主题、键盘/触摸交互、移动端布局、豆瓣信息、缓存和预加载等功能受浏览器、数据源和网络影响。离线缓存不保证所有视频可下载或可离线播放。

## 数据源结构

单个 API 加入「自定义源」，包含多个来源列表的 JSON 文件加入「订阅管理」。订阅链接并非视频 API 本身。

```json
[
  {"id":"my_source","name":"授权视频库","baseUrl":"https://api.example.com/vod","group":"normal","enabled":true,"priority":1}
]
```

支持数组或带 `sources` / `list` 的对象，`id`、`name`、`baseUrl` 必填，`group` 可选 normal / premium，enabled 默认 true，priority 默认 1（较小值优先）。独立高级目录提供额外设置，但不要将这种界面分组当成真正的访问隔离；禁止添加或分享未授权来源。

## 配置

在本地 `.env.local` 或主机环境设置：

| 变量 | 用途 |
|---|---|
| NEXT_PUBLIC_SITE_NAME | 页头名称 |
| NEXT_PUBLIC_SITE_TITLE | 浏览器标题 |
| NEXT_PUBLIC_SITE_DESCRIPTION | 简介 |
| NEXT_PUBLIC_SUBSCRIPTION_SOURCES | 启动时载入的订阅数组，格式 `[{"name":"Example","url":"https://example.com/sources.json"}]` |
| ACCESS_PASSWORD | 实例访问密码 |
| PERSIST_PASSWORD | 是否记住解锁（默认 true，仅设置环境密码时有效） |

NEXT_PUBLIC_* 会进入客户端构建，不放秘密。界面也支持浏览器本地密码；本地密码不是服务端安全机制。自托管时审查访问控制、远端代理、图片域名、缓存、遥测及日志；不要承诺所有数据都留在本机。播放器的过滤选项应仅在来源授权允许时使用，不绕过访问控制或内容提供者限制。

## 构建与部署

```bash
npm run lint
npm run build
npm start
```

默认端口 3000；Next.js 配置使用 standalone 输出。生产容器由 Node22 构建：

```bash
docker build -t kvideo-local .
docker run --rm -p 127.0.0.1:3000:3000 kvideo-local
# 或 docker compose up --build
```

上游也提供 `kuekhaoyang/kvideo:latest` 镜像（amd64/arm64 据原文档，实际需核对镜像版本）。Vercel 可连接自己的仓库，Next.js 预设；仓库保留 Cloudflare Pages 兼容脚本 `npm run pages:build`（`@cloudflare/next-on-pages@1`，输出 `.vercel/output/static`，Functions 使用 `nodejs_compat`）。Next.js 与适配器兼容性需要验证，不能保证当前 Pages 构建可用。Cloudflare/Vercel 计费按实际账户。更新先备份自己的配置、浏览器数据及持久卷，测试后再切换版本，不覆盖现有绑定。

## 开发与许可

参见 [CONTRIBUTING.md](CONTRIBUTING.md)，使用独立分支提 PR，不直接发布。感谢 Next.js、React、Tailwind CSS、Zustand。作者 [KuekHaoYang](https://github.com/KuekHaoYang)，[上游问题反馈](https://github.com/KuekHaoYang/KVideo/issues)。[MIT](LICENSE) 仅适用于软件本身，不自动授予媒体版权。

[上游 Star History](https://www.star-history.com/#KuekHaoYang/KVideo&type=date&legend=top-left) · [上游同步工作流](https://github.com/sky06walker/KVideo/actions/workflows/Github_Upstream_Sync.yml)
