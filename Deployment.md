# 部署

## Docker（推荐）

```bash
git clone <本仓库>
cd libretv

# 设置密码
echo "PASSWORD=your-strong-password" > .env

docker compose up -d --build
# 访问 http://localhost:8080
```

镜像为多阶段构建（`DOCKER_BUILD=1` 时输出 standalone），运行容器不包含构建工具，体积小。

## 镜像分发与版本管理

### 版本号：单一事实来源

版本号**只在 `package.json` 的 `version` 字段维护**：

- `/api/status` 返回的 `version` 由 `next.config.ts` 在构建时读取并注入（`process.env.APP_VERSION`）；
- Docker 镜像 tag 建议与它保持一致，使用者可凭 `/api/status` 的返回值核对部署版本。

改版本只需一处：`npm version patch|minor|major`（会同步更新 `package.json` 并打 git tag）。

### 发布镜像（已自动化）

镜像由 GitHub Actions 自动构建并推送到 **GHCR**：`.github/workflows/docker-publish.yml`。

发布流程（开发者侧只需三步）：

```bash
npm version patch          # 2.0.0 → 2.0.1，自动更新 package.json 并打 git tag
git push
git push --tags
```

推送到 `v*` tag 后，CI 会先校验 tag 与 `package.json` 版本一致（不一致直接失败，防止镜像标签
与 `/api/status` 返回值脱节），再跑类型检查与单测，通过则构建 `linux/amd64` + `linux/arm64`
双架构镜像并推送，产出三个 tag：

- `ghcr.io/librespark/libretv:<版本>`（完整版本）
- `ghcr.io/librespark/libretv:<主.次>`（次版本）
- `ghcr.io/librespark/libretv:latest`

无需配置任何 secrets，`GITHUB_TOKEN` 由 GitHub 自动注入并具备 `packages: write` 权限。
首次发布后，需要到仓库的 **Packages** 页面把镜像可见性设为 Public（默认 Private，拉取需要登录）。

### 使用者侧

```bash
git clone <本仓库> && cd LibreTV
echo "PASSWORD=your-strong-password" > .env
docker compose pull && docker compose up -d     # 拉取 ghcr.io/librespark/libretv:latest
```

锁定特定版本时在 `.env` 中设置：

```bash
LIBRETV_IMAGE=ghcr.io/librespark/libretv:<版本>
```

### 本地源码构建（不经过 CI）

`docker-compose.yml` 同时声明了 `build: .` 与 `image:`，本地没有镜像时会用源码构建
（tag 落在 `ghcr.io/librespark/libretv:latest`）：

```bash
docker compose up -d --build
```

### 构建上下文

仓库含 `.dockerignore`，`node_modules`/`.next`/文档/日志不会进入构建上下文，
`COPY . .` 不会把本地依赖或构建产物带进镜像，也不会因 `.git` 而使 context 膨胀。

### docker-compose.yml

> 以下为快照，以仓库内 [`docker-compose.yml`](https://github.com/LibreSpark/LibreTV/blob/main/docker-compose.yml) 为准（含完整注释）。

```yaml
services:
  libretv:
    build: .
    image: ${LIBRETV_IMAGE:-ghcr.io/librespark/libretv:latest}
    container_name: libretv
    restart: unless-stopped
    ports:
      - "8080:8080"
    # 无状态服务：观看历史在浏览器 IndexedDB、设置在 localStorage，无需挂载卷
    environment:
      # 必填：访问密码（在 .env 中设置，缺失时 compose 启动即报错提醒）
      - PASSWORD=${PASSWORD:?请在 .env 中设置 PASSWORD}
      # 可选：会话/代理签名密钥（多实例部署建议显式设置：openssl rand -hex 32）
      # - PROXY_SECRET=your-secret
      # 可选：Cookie Secure 策略覆盖（不设置时按请求协议自动推导）
      # - COOKIE_SECURE=true
      # 可选：预置采集站（JSON 数组），用户端自动出现且默认勾选
      # - DEFAULT_SOURCES=[{"name":"示例源","url":"https://example.com/api.php/provide/vod"}]
      # 可选：预置直播源（M3U 订阅，JSON 数组），epg 为可选节目单地址
      # - DEFAULT_LIVE_SOURCES=[{"name":"示例直播源","url":"https://example.com/list.m3u","epg":"https://example.com/epg.xml.gz"}]
      # 可选：预置数据源订阅（SourceList JSON 链接，一次下发点播源 + 直播源，超 24h 静默刷新）
      # - DEFAULT_SUBSCRIPTIONS=["https://example.com/sources.json"]
      # 可选：封面图加载方式默认值（direct 直连优先 / proxy 内置代理优先，仅对未主动选择过的用户生效）
      # - DEFAULT_IMAGE_MODE=proxy
      # 可选：自建内网 IPTV 放行（对拉列表、测活、拉流三阶段同时生效，默认关闭以维持 SSRF 防护）
      # - LIVE_ALLOW_PRIVATE=1
      # 可选：代理上游请求超时（毫秒）与重试次数
      # - REQUEST_TIMEOUT=8000
      # - MAX_RETRIES=1
      # 可选：每个搜索源最多抓取的页数（1-50，默认 5），调大会显著增加上游请求量
      # - SEARCH_MAX_PAGES=5
      # 可选：单个搜索源的总死线（毫秒，3s-60s，默认 10000），到点中断该源并标记超时
      # - SEARCH_SOURCE_TIMEOUT_MS=10000
      # 可选：代理请求 UA（豆瓣防盗链等场景）
      # - USER_AGENT=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/122.0.0.0 Safari/537.36
      # 可选：影视榜单推荐源（60s API）实例地址，官方公共实例有限流
      # - 60S_API_BASE=https://60s.crystelf.top
```

配套的 `.env`（与 compose 同级）。`${PASSWORD:?...}` 在缺少该文件时会在启动时直接报错提醒：

```bash
PASSWORD=your-strong-password
# 可选：会话/代理签名密钥，单实例可不设（不设时从 PASSWORD 派生）
# PROXY_SECRET=            # openssl rand -hex 32
# 可选：锁定镜像版本
# LIBRETV_IMAGE=ghcr.io/librespark/libretv:<版本>
```

几点说明：

- JSON 数组形式的变量（`DEFAULT_SOURCES` / `DEFAULT_LIVE_SOURCES` / `DEFAULT_SUBSCRIPTIONS`）必须是合法 JSON，解析失败只会告警并**整体忽略**，不影响站点启动；
- **无需挂载卷**：服务无状态，升级即 `docker compose pull && docker compose up -d`，用户数据留在浏览器端；
- 建议用反向代理（Nginx / Caddy）终结 HTTPS 后转发到 8080，避免密码在公网明文传输；登录本身不依赖 HTTPS——会话 cookie 的 `Secure` 按 `x-forwarded-proto` 自动推导，纯 HTTP 部署也能正常登录；
- 各变量含义与默认值见 [Configuration](Configuration)。

## 免 Docker（预构建包）

每个版本都在 [Releases](https://github.com/LibreSpark/LibreTV/releases) 附一个 `libretv-<版本>-standalone.tar.gz` 与对应的 `SHA256SUMS`，解压后直接用 Node 启动——不需要 Docker，也不需要构建。要求 Node.js ≥ 18。

```bash
VER=<版本>    # 以 Releases 中的实际版本为准，也可用 /api/status 返回的 version 核对
curl -LO "https://github.com/LibreSpark/LibreTV/releases/download/v${VER}/libretv-${VER}-standalone.tar.gz"
curl -LO "https://github.com/LibreSpark/LibreTV/releases/download/v${VER}/SHA256SUMS"
sha256sum -c SHA256SUMS

mkdir -p libretv                      # 包内没有顶层目录，目标目录必须先存在
tar -xzf "libretv-${VER}-standalone.tar.gz" -C libretv
cd libretv
PASSWORD=your-password PORT=8080 node server.js
```

Windows（PowerShell，Windows 10 及以上自带 `tar`）：

```powershell
mkdir libretv
tar -xzf .\libretv-<版本>-standalone.tar.gz -C .\libretv
cd libretv
$env:PASSWORD="your-password"; $env:PORT="8080"; node .\server.js
```

> 在 Git Bash 里启动时，`HOSTNAME` 会被设成机器名，而 `server.js` 拿它当绑定地址；若出现绑定异常，显式指定 `$env:HOSTNAME="127.0.0.1"`（仅本机）或 `"0.0.0.0"`（局域网可访问）。

几点说明：

- 包内是 Next.js standalone 产物（`server.js` + `public` + 静态资源 + 运行时依赖），**与 CPU 架构无关**，x86_64 / arm64 / armv7 都能跑，适合用不了 Docker 的设备（如 ARMv7 路由器）；
- **不传 `PORT` 时监听 3000**（`server.js` 的默认值），与镜像内的 8080 不同，按需显式指定；
- 包内**不含 `.env`**，所有配置走环境变量，语义与 Docker 部署完全一致，见 [Configuration](Configuration)；
- 包内不含 `sharp`（本项目不开图片优化，封面走代理原图），因此不带任何平台相关的原生模块；
- 升级即下载新版包、解压到新目录后切换，用户数据在浏览器端，无需迁移。

## 手动部署

要求 Node.js ≥ 20（推荐 22）：

```bash
npm ci
PASSWORD=your-password npm run build
PASSWORD=your-password npm start          # 默认 8080 端口
```

> 注意：`output: 'standalone'` 仅在 `DOCKER_BUILD=1` 时启用，本地 `next start` 无需（也不兼容）standalone。

### 生产建议

- 使用反向代理（Nginx / Caddy）终结 HTTPS，转发到 8080，并确保传递 `x-forwarded-proto`（cookie 的 `Secure` 由它推导；未传递时不影响登录，只是少一层保护，可用 `COOKIE_SECURE=true` 强制）；
- 设置 `PROXY_SECRET` 而非依赖 PASSWORD 派生，避免更换密码导致全员会话失效以外的副作用。

## 环境变量

完整列表见 [Configuration](Configuration)。最小可运行配置只有一个 `PASSWORD`。

## 健康检查与验证

```bash
curl http://localhost:8080/api/status
# {"passwordRequired":true,"verified":false,"version":"2.0.0"}

# 未登录访问受保护接口应返回 401
curl -X POST http://localhost:8080/api/search -d '{}' -H 'Content-Type: application/json' -i | head -1
# HTTP/1.1 401 Unauthorized

# SSRF 防护应拦截内网地址
curl -i "http://localhost:8080/api/proxy/http%3A%2F%2F127.0.0.1%3A8080%2F" | head -1
# HTTP/1.1 400/403
```

## 升级

1. `git pull`
2. `npm ci && npm run build`（Docker 部署改为 `docker compose pull && docker compose up -d`，源码构建则为 `docker compose up -d --build`）
3. 用户数据（历史/进度/设置）在浏览器端，升级无感迁移。
4. 可通过 `/api/status` 的 `version` 字段核对线上版本是否已更新。

## 从旧版迁移

- 旧版打开「设置 → 配置文件 → 导出」，新版「设置 → 数据 → 配置导入导出 → 导入配置」选择同一文件即可迁移点播源、直播源与观看历史；
- 旧版 localStorage 各零散 key 不会被读取，仅识别标准导出 JSON；
- 旧版的 `PASSWORD` 环境变量直接沿用（明文比对改为服务端恒定时间比较，用户无感知）。

## 本地开发

见 [Development](Development)（开发环境、测试、发布流程与文档结构说明）。
