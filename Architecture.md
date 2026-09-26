# 架构

## 技术栈

| 层 | 技术 | 说明 |
| --- | --- | --- |
| 框架 | Next.js 15（App Router）+ React 19 | 服务端 API Routes 与客户端页面同仓 |
| 语言 | TypeScript（strict） | 全量类型覆盖 |
| 样式 | Tailwind CSS（构建期编译）+ CSS 变量主题 | 亮暗双主题，`darkMode: 'class'` |
| 数据获取 | TanStack Query | 搜索/详情/推荐数据的缓存、重试、失效 |
| 客户端状态 | Zustand（persist → localStorage） | 点播源/直播源列表、订阅与播放设置 |
| 持久化 | Dexie（IndexedDB） | 观看历史、播放进度、搜索历史 |
| 播放 | ArtPlayer + hls.js | 广告过滤 loader、代理回退 |

## 目录结构

```
libretv/
├── src/
│   ├── app/
│   │   ├── page.tsx                # 首页：搜索 + 推荐区（?s= URL 驱动）
│   │   ├── watch/page.tsx          # 播放页（唯一入口，URL 即状态）
│   │   ├── live/page.tsx           # 直播页（?url=&name=&tvgId=&epg= 深链）
│   │   ├── about/page.tsx
│   │   ├── layout.tsx              # 主题无闪烁内联脚本 + Providers
│   │   ├── manifest.ts             # PWA manifest
│   │   └── api/                    # 服务端 Route Handlers
│   │       ├── auth/route.ts       # 登录/登出/会话状态
│   │       ├── status/route.ts     # 站点状态（含预置采集站/直播源下发）
│   │       ├── search/route.ts     # 聚合搜索（?stream=1 NDJSON 逐源推送 + 源级总死线 + 过滤）
│   │       ├── detail/route.ts     # 详情（列表接口 → 详情页 HTML 降级）
│   │       ├── douban/route.ts     # 豆瓣推荐（直连 + 缓存 + 代理降级）
│   │       ├── bangumi/calendar/   # Bangumi 每日放送（免 key）
│   │       ├── hot-list/route.ts   # 影视榜单（60s API：豆瓣周榜 + 百度热播）
│   │       ├── source-list/route.ts# 订阅拉取（自动识别 LibreTV 源列表 / TVBOX 配置）
│   │       ├── publish/route.ts    # 源列表发布到公开粘贴板，返回订阅链接
│   │       ├── proxy/[url]/route.ts# 点播流式代理（SSRF 防护 + m3u8 重写）
│   │       └── live/               # 直播模块 API
│   │           ├── playlist/       # M3U 订阅拉取解析（缓存 10min + format=m3u 导出）
│   │           ├── epg/            # XMLTV 节目单（gzip、24h 窗口、缓存 6h）
│   │           ├── probe/          # 分片级批量测活（单批 50、并发 8）
│   │           └── stream/[url]/   # 直播流长连接代理（响应头 15s 超时，body 不限时长）
│   ├── components/                 # UI 组件（见下）
│   └── lib/                        # 纯逻辑库（可单元测试）
│       ├── cms-parser.ts           # Apple CMS 解析（列表/详情/详情页爬取；兼容无结果返回 list:null 的源）
│       ├── m3u-parser.ts           # M3U 直播播放列表解析（tvg-id/logo/分组、去重）
│       ├── xmltv.ts                # XMLTV 解析（gzip、时区、时间窗裁剪、当前/下一档）
│       ├── live-cache.ts           # 直播大对象 TTL 缓存（EPG，独立于通用缓存）
│       ├── env-sources.ts          # DEFAULT_SOURCES 环境变量解析
│       ├── env-live-sources.ts     # DEFAULT_LIVE_SOURCES 环境变量解析
│       ├── source-list.ts          # 订阅格式（LibreTV-SourceList）归一化与上限控制
│       ├── tvbox-parser.ts         # TVBOX 配置兼容解析（sites/lives → 本站源结构）
│       ├── subscription-sync.ts    # 订阅同步流程（拉取 → 归一化 → 写入 store 与同步状态）
│       ├── source-list-publish.ts  # 源列表发布到公开粘贴板（多后端降级 + 超时控制）
│       ├── m3u8.ts                 # m3u8 重写与广告过滤
│       ├── ssrf.ts                 # 内网地址识别与 DNS 校验
│       ├── auth.ts                 # 会话签名/校验、登录限流
│       ├── douban.ts               # 豆瓣数据获取（降级链 + TTL 缓存）
│       ├── bangumi.ts              # Bangumi 每日放送（免 key，星期分组）
│       ├── douban-weekly.ts        # 影视榜单聚合（60s API，六个榜单归一化）
│       ├── fetch-utils.ts          # 超时/重试/内存缓存/最终重定向 URL（支持外部 signal 与单次超时合并中断）
│       ├── db.ts                   # Dexie schema 与历史/进度 CRUD
│       ├── store.ts                # Zustand 全局设置（含直播订阅/收藏/最近、点播源健康度与自动停用）
│       ├── client-api.ts           # 客户端 API 封装（401 → 全局登录框）
│       └── utils.ts                # 时间格式化、图片代理 URL、sha256 等
├── Dockerfile / docker-compose.yml
└── README.md                       # 精简版说明，细节指向本 Wiki（独立仓库 libretv-wiki）
```

## 组件一览

| 组件 | 职责 |
| --- | --- |
| `providers.tsx` | QueryClient + Theme + Toast + Auth 四层 Provider 嵌套 |
| `theme.tsx` | 亮暗主题上下文与三态切换按钮（light/dark/system） |
| `auth.tsx` | 认证上下文；监听全局 401 事件弹出登录框 |
| `header.tsx` | 顶部导航（Logo / 搜索 / 历史 / 设置入口） |
| `drawer.tsx` | 通用右侧抽屉骨架：滚动锁、焦点圈闭、水平滑入/退出、单滚动区布局 |
| `icon.tsx` | 统一 SVG 图标集（替代散落各处的 Unicode 符号） |
| `confirm-dialog.tsx` | 破坏性操作确认弹窗（分级确认中的「重操作」） |
| `search`（page.tsx 内联） | 搜索框（聚焦展开历史下拉、与浮层拼成同一面板）、结果网格（流式逐源增量渲染 + 超时/失败源标识）、空态引导 |
| `search-history.tsx` | 最近搜索下拉：`useSearchHistory`（聚焦/过滤/键盘选择/外部点击收起/删除与可撤销清空）+ 浮层组件，首页与顶栏共用 |
| `douban-section.tsx` | 首页推荐区（RecommendSection）：豆瓣 / Bangumi / 影视榜单三源按设置分支渲染 |
| `video-card.tsx` | 搜索结果卡片 / 豆瓣卡片（封面多级降级） |
| `detail-modal.tsx` | 详情弹窗（海报 + 元信息 + 剧集 + 复制链接） |
| `source-manager.tsx` | 设置抽屉：顶部两级导航（源管理：点播源 / 直播源 / 数据源订阅 · 偏好设置 · 数据：配置导入导出）；点播源面板含搜索、批量选择、批量测活与撤销删除；数据源订阅面板含整体启停开关、「导出数据源」与「发布为链接」；配置导入导出在导入前预览确认 |
| `settings-shared.tsx` | 设置面板共享件：标题/开关（`Switch`，设置项与订阅行共用）/下拉/空态/搜索框/探活徽章/健康度徽章（含「订阅已停用」提示） |
| `states.tsx` | 状态占位组件：空态 / 加载 / 错误，统一图标与文案层级 |
| `use-focus-trap.ts` | 焦点圈闭 hook：抽屉与弹窗内的 Tab 循环与初始聚焦 |
| `history-panel.tsx` | 观看历史抽屉（Dexie liveQuery 实时刷新；清空需确认、单条可撤销） |
| `player-shell.tsx` | ArtPlayer/HLS 封装：广告过滤、快捷键、长按倍速、代理回退 |
| `live-player.tsx` | 直播播放器（独立于点播）：协议分发（hls.js/mpegts.js 动态加载）、代理回退、H.265 提示 |
| `live-channel-list.tsx` | 直播频道侧栏：分组标签条、搜索、收藏/最近、批量测活状态点与筛选 |
| `live-epg-panel.tsx` | 节目单面板：当前节目进度、接下来列表、按需查询 |
| `live-source-manager.tsx` | 设置抽屉「直播源」面板：订阅增删（删除支持撤销）、搜索/筛选、批量启用、探活、导出 .m3u |
| `use-source-probe.ts` | 点播源批量测活 hook：受控并发、进度回传、可取消，结果写入统一健康度 |
| `switch-source.tsx` | 换源面板：跨源搜索 → 同名匹配 → 测速排序 → 切换 |
| `toast.tsx` | 并行堆叠 Toast + 全局 Loading 遮罩；支持「撤销」操作按钮与自定义时长 |

## 数据流

### 搜索

```
浏览器                      服务端                        上游
  │ POST /api/search?stream=1│                            │
  │ {wd, sources[], filter}  │── 并行 fetch（页 8s 超时）──→│ 采集站 ×N
  │                          │   每源受总死线约束（默认 10s）│
  │← NDJSON {type:'source'}  │── 每源结算即推送 ────────────│
  │← NDJSON {type:'done'}    │ 合并/去重/排序/成人过滤       │
```

- 首页搜索走 **`?stream=1` NDJSON 流式模式**：每个源结算后立即推送 `{type:'source', sourceKey, ok, list, error?, timedOut?, ms}`，健康源的结果边到边渲染，不再等慢源超时；全部结算后推送聚合好的 `{type:'done', list, failures[]}` 并写入 60s 短缓存（缓存命中时只回一条 done 事件）；
- 换源等场景走默认 JSON 模式，行为与旧版一致；
- 每页请求 8s 超时；每个源另有总死线 `SEARCH_SOURCE_TIMEOUT_MS`（默认 10s），到点中断该源所有在途请求并标记 `timedOut: true`，坏源最多拖 10s；
- 客户端把自定义点播源配置随请求上传（源配置仅存于用户浏览器）；
- 单源失败进入 `failures`（带 `timedOut` 标识，前端以 ⏱ 超时 / ✗ 失败区分展示），不影响其他源结果；
- 逐源结果同时滚动更新健康度（见 [Data-Sources · 源可用性](Data-Sources#源可用性测试与自动停用)），连续失败的源按阶梯自动停用（30 分钟 → 24 小时 → 长期，成功一次降一级）；
- 参与搜索的源会先剔除两类：处于自动停用期的、以及所属订阅被整体停用的（后者是无损过滤，不改动勾选状态）；
- React Query 以 `['search', wd, selectedKeys, filter]` 为缓存键。

### 播放

```
/watch?source=key&id=vodId&index=n&title=..&sourceUrl=..
  │
  ├─ resolveSource(): 从 Zustand store 取点播源配置（URL 参数兜底，支持分享链接）
  ├─ GET /api/detail → episodes[] → 当前集 URL
  └─ PlayerShell(ArtPlayer+hls)
       ├─ 直连 m3u8
       └─ 致命网络错误 → /api/proxy/<url> 重试一次（cookie 鉴权）
```

进度：`video:timeupdate`（5s 节流）+ 暂停 + 卸载 → IndexedDB `progress`；
历史：进入播放页 2s 后 upsert，仅存定位信息（`sourceKey + vodId + episodeIndex`），不存全集 URL。

### 换源

`switch-source.tsx` → `POST /api/search`（按标题）→ 每源取完全同名结果（否则第一条）→ `GET /api/detail` 并发测速（接口耗时）→ 按速度排序展示 → 切换时保留集数索引。

### 直播

```
/live?url=..&name=..&tvgId=..&epg=..
  │
  ├─ GET /api/live/playlist?url=<m3u>   （服务端拉取解析，缓存 10min）
  │     └─ m3u-parser → LiveChannel[] → 分组合并去重
  ├─ LivePlayer
  │     ├─ m3u8 → hls.js（直播参数）/ .flv → mpegts.js（动态 import）
  │     └─ 直连失败 → /api/live/stream/<url> 重试（响应头 15s 超时，body 长连接透传）
  ├─ GET /api/live/probe                （批量分片级测活：manifest → variant → 分片）
  └─ GET /api/live/epg?url=<xmltv>&channel=<tvgId>   （服务端缓存 6h，按需查询）
```

直播订阅/启用/收藏/最近观看存于 zustand persist；频道列表不落库。详见 [Live-IPTV](Live-IPTV)。

## 与旧版的架构差异

| 维度 | 旧版 | 本版 |
| --- | --- | --- |
| API 层 | 浏览器内 monkey-patch `window.fetch` 假装 `/api/*` | 真实服务端 Route Handlers |
| 聚合搜索位置 | 用户浏览器（IP 暴露、无法缓存） | 服务端 |
| 鉴权 | 页面下发 sha256(password)，`auth=` 哈希即凭证 | httpOnly cookie + HMAC 签名会话 |
| m3u8 分片 | 重写为 `/proxy/...` 但丢失鉴权参数 → 401 | cookie 同源自动携带，天然通过 |
| 页面间状态 | URL + localStorage 双总线（10+ key） | URL 即状态 + IndexedDB |
| 播放入口 | watch.html → player.html 跳转链 | 单一 `/watch` 路由 |
| 转义 | 4 种手工转义函数，存在 XSS 缺口 | React 自动转义，无 innerHTML |
| 主题 | 无 | CSS 变量 + class 策略，三态切换 |
