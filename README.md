# quarkDav-plus · 夸克网盘 WebDAV（管理页增强版）

把夸克网盘挂载成标准 WebDAV 服务，让 Infuse / VidHub / nPlayer / 网易爆米花等播放器直接访问网盘里的影视资源。基于夸克 TV 端 API（扫码登录，无需 cookie），纯 Node.js 实现，零第三方依赖。

## 出处与致谢

本项目是 [H2orange/quarkDav](https://github.com/H2orange/quarkDav) 的修改版。原项目将 AList / OpenList 的 `quark_uc_tv` 驱动（QuarkTV / UCTV）移植为 Node.js，并提供 WebDAV 服务与管理台；本仓库在此基础上做管理页与播放选项的增强。原项目的 MIT 许可证见 [LICENSE](LICENSE)，版权归原作者所有。

夸克 TV 接口实现参考：

- 原项目：<https://github.com/H2orange/quarkDav>
- 驱动来源：AList / OpenList `drivers/quark_uc_tv`

## 与原项目的功能区别

| 功能 | 原项目 quarkDav | 本修改版 |
| --- | --- | --- |
| 默认播放组合 | 302 重定向 + 下载（原画直链） | 302 重定向 + 流式（HLS 转码流） |
| 链接方法 | 只有下载（原画直链） | 下载 / 流式 可切换，管理页控制 |
| 流式取不到时 | 无流式功能 | 自动回退下载（原画直链） |
| 流式清晰度选择 | 无 | 挑最高可用清晰度（4k > 2k > super > high > normal > low） |
| 流式链接缓存 | 无 | 4 分钟缓存，减少重复取链 |
| WebDAV 策略切换 | 只能靠环境变量 `DAV_MODE`，改完重启 | 管理页切换 302 重定向 / 本机代理，立即生效 |
| 设置持久化 | 无 | 管理页设置存 `data/settings.json`，重启不丢，优先于环境变量 |
| 设备 ID | 管理页不显示、无法更改（只能改 `data/token.json`） | 管理页显示 / 自定义 / 随机生成 / 复制，立即生效 |
| 管理页 UI | 单列卡片 | 仪表盘式布局，四张功能卡片（挂载信息 / 播放设置 / 挂载密钥 / 设备ID），手机端单列 |
| 下拉选择框 | 浏览器原生 | OpenList 风格自定义下拉（悬浮列表、选中高亮带对勾） |
| 复制挂载信息 | 端口/协议写死 443/https | 按当前面板地址自动识别端口与协议 |
| 网页播放链接 | 可能被夸克 CDN Referer 防盗链拦截（403） | 加 `noreferrer`，避免携带管理台 Referer |

相同部分：扫码登录、token 自动续期、管理员口令保护（PBKDF2 + 签名会话）、挂载密钥（路径鉴权，可自定义/随机/轮换）、网页文件浏览、WebDAV `OPTIONS / PROPFIND / GET / HEAD` 与 Range 支持，均与原项目一致。

### 播放选项说明

两个维度互相独立，和 OpenList 的概念对应：

- **WebDAV 策略**：`302 重定向`（播放器直连夸克 CDN，服务器零视频流量）/ `本机代理`（服务器中转，兼容不跟随跳转的客户端）。
- **链接方法**：`流式`（夸克云端转码 HLS，播放流畅，画质有上限；对应 OpenList 的 streaming）/ `下载`（原文件直链，画质无损；对应 OpenList 的 download）。

注意：夸克对下载直链有单连接限速，播放器单连接拉原画可能只有约 100KB/s，SVIP 也不例外（SVIP 加速主要在官方客户端）。播放场景建议用流式；想播原画可尝试本机代理。

## 管理页预览

![管理页示意图](docs/images/management-panel.svg)

管理页是仪表盘式布局（桌面两列、手机单列），四个卡片：

- **挂载信息**：WebDAV 地址、用户名、密码，一键复制后粘贴到播放器（Infuse / VidHub / nPlayer 等）即可挂载。
- **播放设置**：两个 OpenList 风格的下拉框。点开是悬浮列表，选中项高亮带对勾，点选即保存、立即生效，无需重启：
  - **WebDAV 策略**：`302 重定向` / `本机代理`
  - **链接方法**：`流式` / `下载`（流式取不到时自动回退下载原画）
- **挂载密钥**：查看、修改或随机生成 `/dav/<密钥>/` 里的密钥；改完旧地址立即失效，播放器里要同步更新。
- **设备ID**：显示当前设备 ID，可手动填写保存，或点「随机生成」换一个新的（写回 `token.json`，登录态保留）。

页面下方还有文件列表，可浏览目录、查看大小，点「打开/播放」直接试播。

## 快速开始

```bash
npm start
# 打开 http://localhost:8080
```

1. 首次访问设置管理员密码（≥ 8 位）。
2. 点「获取登录二维码」，用夸克 App 扫码并确认。
3. 管理页显示挂载地址，形如 `http://localhost:8080/dav/<密钥>`，点「一键复制挂载信息」粘贴到播放器即可。

## 环境变量

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `PORT` | `8080` | 监听端口 |
| `DAV_MODE` | `redirect` | 初始 WebDAV 策略：`redirect` / `proxy`。管理页保存过设置后以 `data/settings.json` 为准 |
| `WEBDAV_TOKEN` | 自动生成 | 挂载密钥，覆盖磁盘上的配置 |
| `WEBDAV_USER` | `admin` | Basic 认证用户名（回退用） |
| `WEBDAV_PASS` | `admin` | Basic 认证密码（回退用） |
| `SESSION_HOURS` | `12` | 管理台会话有效期（小时） |

## 数据文件

运行时状态在 `data/` 目录（已加入 `.gitignore`，请勿提交或公开分享，内含登录凭据）：

- `token.json`：夸克登录状态（设备 ID / accessToken / refreshToken / queryToken）
- `admin.json`：管理员密码哈希
- `admin_secret.txt`：会话签名密钥
- `webdav_pass.txt`：WebDAV 挂载密钥
- `settings.json`：管理页保存的播放设置（WebDAV 策略 / 链接方法）

升级覆盖代码时请保留现有 `data/` 目录。

## 开发

管理页源码在 `public/login.html`，服务端实际下发的是内嵌生成的 `src/consoleHtml.mjs`。修改管理页后运行：

```bash
npm run build:html
```

`src/worker.mjs` 是原项目保留的 Cloudflare Workers 入口（状态存 KV，绑定名 `MYDAV_KV`）；本仓库不附带 `wrangler.toml`，要用 Workers 部署需自行添加配置并创建 KV 命名空间。Node 部署不需要它。

## 许可证

MIT，见 [LICENSE](LICENSE)。本项目为社区修改版，与夸克、阿里巴巴无任何关联；请遵守夸克服务条款，仅供个人学习与自用。
