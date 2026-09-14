# LibreTV Wiki

欢迎来到 LibreTV 的项目文档。LibreTV 是一个免费的在线视频聚合搜索与观看平台，基于 Next.js 15 重构。

## 文档目录

| 文档 | 内容 |
| --- | --- |
| [Architecture](Architecture) | 系统架构、目录结构、数据流、技术选型说明 |
| [Deployment](Deployment) | Docker / 手动部署、环境变量、升级指南 |
| [Configuration](Configuration) | 环境变量详解、主题系统、点播源/直播源管理、数据源订阅、搜索历史、配置导入导出 |
| [Data-Sources](Data-Sources) | 点播源（Apple CMS）接入说明、自定义 API 格式、健康度与分级停用、数据源订阅与分享（导出文件 / 一键发布链接） |
| [Live-IPTV](Live-IPTV) | 直播 / IPTV：M3U 源（手动 / 订阅导入 / 预置）、频道浏览、HLS/FLV 播放、节目单、批量测活 |
| [Recommendations](Recommendations) | 首页推荐源（豆瓣 / Bangumi / 影视榜单）、切换与自部署 |
| [Player](Player) | 播放器功能、快捷键、广告过滤、代理回退、进度与历史 |
| [Proxy-Security](Proxy-Security) | 代理鉴权设计、SSRF 防护、安全模型与旧版对比 |
| [FAQ](FAQ) | 常见问题排查 |

## 快速开始

```bash
# Docker 部署（推荐）
echo "PASSWORD=your-password" > .env
docker compose up -d

# 本地开发
npm install
PASSWORD=dev-password npm run dev   # http://localhost:8080
```

## 核心特性

- **聚合搜索**：多采集站服务端并行搜索，流式逐源呈现（健康源结果即时渲染，不等坏源超时），单源失败不影响整体，用户 IP 不暴露给第三方
- **异常源自动治理**：按源记录搜索健康度，连续失败/超时的源逐级停用（30 分钟 → 24 小时 → 长期），每成功一次降一级，设置中可一键恢复
- **跨源同名聚合**：同名影片合并为一张卡片，展开即可比较和选择各来源
- **搜索历史下拉**：搜索框聚焦即展开最近关键词，输入时实时过滤、支持键盘选择与逐条删除，不占首屏
- **HLS 播放**：ArtPlayer + hls.js，广告分片过滤、自动连播、倍速、快捷键、移动端长按 3 倍速
- **直播 / IPTV**：M3U 订阅解析，`/live` 页面按分组浏览、搜索频道并站内播放（HLS + HTTP-FLV），支持 XMLTV 节目单（EPG）与分片级批量测活
- **智能回退**：视频直连失败（CORS / 防盗链）时自动改走内置代理重试
- **进度同步**：播放进度与观看历史存于本机 IndexedDB，精确到秒的续播
- **换源测速**：跨源搜索同名资源并测速排序，一键切换保留集数位置
- **源测试与订阅**：单个探活与批量测活；订阅可整体启停（无损可逆）；一份订阅 JSON 可同时下发点播源与直播源，支持导出文件或一键发布为订阅链接
- **首页推荐**：豆瓣 / Bangumi 新番 / 影视榜单三源可选，服务端直连 + 缓存，免 key 免配置
- **亮暗主题**：跟随系统 / 手动切换，无首屏闪烁
- **PWA**：可安装到桌面 / 主屏幕

## 与旧版（静态 HTML + Express）的关系

本项目是 [LibreTV 旧版](https://github.com/LibreSpark/LibreTV/tree/backup-2025)（backup-2025 分支）的完整重构。功能对齐的同时修复了旧版的多项问题（历史记录 XSS、m3u8 分片鉴权丢失、密码哈希暴露等），架构差异详见 [Architecture](Architecture)。
