# KVideo · Video catalogue and player

[简体中文](README.md) · English

![KVideo](public/icon.png)

A self-hosted video catalogue, search and playback application using Next.js 16, React 19, Tailwind CSS 4 and Zustand, with a Liquid Glass interface. It is not a movie library and confers no rights to access media. Add, play and cache only content you own or have explicit permission to use; respect source terms, geography and access restrictions.

Upstream: [KuekHaoYang/KVideo](https://github.com/KuekHaoYang/KVideo) · Community fork: [sky06walker/KVideo](https://github.com/sky06walker/KVideo) · Demos recorded in the original README: [Pages](https://kvideo.pages.dev/) / [Vercel](https://kvideo.vercel.app/) (third-party availability is not guaranteed).

## Quick start

Use Node.js 22 (matching the Dockerfile) and npm.

```bash
git clone https://github.com/NornsInteractive/KVideo.git
cd KVideo
npm ci
npm run dev
```

Open http://localhost:3000. In Settings, add an authorized video API or subscription configuration; search and open a result. The player supports HLS, seeking, volume, playback speed and fullscreen. Watch history and progress enable resuming. Themes, keyboard/touch controls, responsive layouts, Douban metadata, caching and preloading depend on browser, source and network conditions. Offline caching does not guarantee every video can be downloaded or played offline.

## Source structure

Add an individual authorized API under Custom Sources, or a JSON file containing multiple sources under Subscription Management. A subscription URL is not the video API itself.

```json
[
  {"id":"my_source","name":"Authorized library","baseUrl":"https://api.example.com/vod","group":"normal","enabled":true,"priority":1}
]
```

Use an array or an object containing `sources` / `list`. Required: `id`, `name`, `baseUrl`. Optional: group normal/premium, enabled (default true), priority (default 1, lower first). A separate premium catalogue includes its own settings, but UI grouping is not proof of access isolation. Do not add or share unauthorized sources.

## Configuration

Set variables in local `.env.local` or the hosting environment:

| Variable | Purpose |
|---|---|
| NEXT_PUBLIC_SITE_NAME | Header name |
| NEXT_PUBLIC_SITE_TITLE | Browser title |
| NEXT_PUBLIC_SITE_DESCRIPTION | Description |
| NEXT_PUBLIC_SUBSCRIPTION_SOURCES | Initial subscription array: `[{"name":"Example","url":"https://example.com/sources.json"}]` |
| ACCESS_PASSWORD | Instance access password |
| PERSIST_PASSWORD | Remember unlock state (default true, applies when environment password is set) |

NEXT_PUBLIC_* values go into the client build; never put secrets there. The UI also supports browser-local passwords, which are not server security. Review access controls, upstream proxy requests, image domains, cache, telemetry and logs before self-hosting; do not assume all data remains local. Use player filtering only as authorized by the source, never to defeat access controls or provider restrictions.

## Build and deployment

```bash
npm run lint
npm run build
npm start
```

Default port is 3000; Next.js uses standalone output. The production Dockerfile builds with Node22:

```bash
docker build -t kvideo-local .
docker run --rm -p 127.0.0.1:3000:3000 kvideo-local
# or docker compose up --build
```

Upstream also provides `kuekhaoyang/kvideo:latest` (amd64/arm64 per original docs; check actual image/version). Vercel can connect your repository with its Next.js preset. This repository retains a Cloudflare Pages compatibility script `npm run pages:build` (`@cloudflare/next-on-pages@1`, output `.vercel/output/static`, Functions flag `nodejs_compat`); Next.js/adapter compatibility requires testing and current Pages build success is not guaranteed. Hosting costs depend on your account. Back up your configuration, browser data and persistent volumes before updates; test separately before switching versions, preserving existing bindings.

## Development and license

See [CONTRIBUTING.md](CONTRIBUTING.md). Use a separate branch and pull request; don't deploy directly. Thanks to Next.js, React, Tailwind CSS and Zustand. Author: [KuekHaoYang](https://github.com/KuekHaoYang), [upstream issues](https://github.com/KuekHaoYang/KVideo/issues). [MIT](LICENSE) covers software, not media rights.

[Upstream Star History](https://www.star-history.com/#KuekHaoYang/KVideo&type=date&legend=top-left) · [Upstream sync workflow](https://github.com/sky06walker/KVideo/actions/workflows/Github_Upstream_Sync.yml)
