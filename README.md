# 拾光册 · Qzone Archive Web

[![CI](https://github.com/YouRen1320/qzone-archive-web/actions/workflows/ci.yml/badge.svg)](https://github.com/YouRen1320/qzone-archive-web/actions/workflows/ci.yml)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

一个非官方、隐私优先的 QQ 空间临时归档网页。用户通过 QQ 扫码登录，服务器为每个任务创建独立临时目录和 SQLite，完成后既能在网页里直接翻阅，也能把完整 ZIP 下载到电脑或手机；服务端数据会自动删除。

[在线体验](https://qzone.iyouren.top/)（归档真实数据前，请先阅读下方的运行边界与风险）

![拾光册线上首页：雨窗前的临时归档入口](docs/images/product-homepage.jpg)

_2026 年 9 月 7 日摄于线上首页；画面不包含 QQ 号、登录二维码、任务令牌或归档内容。_

> [!IMPORTANT]
> 本工具只能保存 QQ 在归档时仍然通过互动列表接口返回的内容。没有进入互动列表、已永久删除或媒体地址已经失效的数据，无法保证找回。

## 归档到一半断了，重试会漏掉一页吗？

[写入一页记录](backend/src/database.rs)时，`save_page` 把记录和下一页游标放进同一个 SQLite 事务。提交前中断，两者一起回退。提交后再读到相同的记录，程序按所有者和记录标识更新已有行。每个任务使用独立目录，进程重启后需要重新扫码才能继续。

无需扫码即可验证写入逻辑。在 `backend/` 目录运行 `cargo test --locked saves_deduplicated_feeds_checkpoint_and_media`，查看重复写入后留下的记录、媒体和断点。[任务排队与恢复](backend/src/job.rs) · [测试范围与人工验证项](docs/testing.md)

## 为什么做成这样

- **没有账号系统和共享用户数据库**：任务之间没有共用的数据表。
- **一次一人**：初始部署默认只运行一个归档任务，其他任务按先后顺序排队并显示前方人数。
- **Cookie 不落盘**：QQ 登录 Cookie 只存在于 Rust 进程内存，不返回前端、不写日志、不进入导出包。
- **任务级临时 SQLite**：每页事务提交、去重和断点都在当前用户的临时文件中完成。
- **用完即删**：未开始的任务 20 分钟后清理，完成或暂停的数据保留 2 小时；下载后缩短为 10 分钟，也支持立即删除。
- **占位有上限**：连续 5 分钟没有新进度或单次运行满 60 分钟会自动暂停，保留断点并立即让出执行位。
- **导出可带走**：ZIP 内含离线查看器、原始 JSONL、SQLite、清单，以及成功下载的媒体文件。
- **完成即刻翻阅**：恢复完成后，当前页面自动进入记录；搜索、年份和分类均按页读取，不必先下载。
- **手机友好**：响应式页面提供同机保存二维码后从 QQ 相册识别的入口。
- **烟雨江南界面**：六个真实任务阶段对应六处雨中空间；WebGL 只做渐进增强，关闭动效或不支持时仍可完成全部操作。

## 工作流程

```text
浏览器
  │  私密任务 Cookie（非 QQ Cookie）
  ▼
Nginx / HTTPS
  ▼
Rust + Axum 单体服务
  ├── QQ 扫码会话（仅内存）
  ├── 全局单任务执行槽
  └── 每任务独立目录
      ├── status.json
      ├── archive.sqlite3
      ├── media/
      └── export/qzone-archive.zip
```

详细说明见 [架构](docs/architecture.md)、[安全模型](docs/security.md) 和 [HTTP API](docs/api.md)。

## 导出包内容

| 文件 | 用途 |
| --- | --- |
| `records.json` | v2 安全阅读器使用的结构化记录，不执行归档内脚本 |
| `index.html` + `data.js` | 兼容旧使用方式的简易离线页面 |
| `raw-feeds.jsonl` | QQ 返回的原始互动记录，一行一条 JSON |
| `archive.sqlite3` | 任务自己的完整结构化 SQLite，便于二次开发 |
| `manifest.json` | 导出版本、完整性和媒体统计 |
| `media/` | 本次成功下载的图片和视频 |

导出包不包含 QQ Cookie。

恢复完成后，当前网页会自动打开记录。ZIP 是可长期保存的完整备份；其中仍保留 `index.html` 与 `data.js`，方便电脑端离线查看和兼容既有导出结构，但本站不再提供“打开已有 ZIP”入口。

## 本地运行

需要 Docker 26+ 和 Compose v2：

```bash
cp env.example .env
docker compose -f compose.yml -f compose.local.yml up -d --build
curl --fail http://127.0.0.1:8091/api/health
```

本地 HTTP 测试时，将 `.env` 中的配置调整为：

```dotenv
QZONE_PUBLIC_ORIGIN=http://localhost:8091
QZONE_SECURE_COOKIES=false
```

然后访问 <http://localhost:8091>。

`compose.yml` 只使用已经构建好的镜像，供生产部署使用；`compose.local.yml` 才会从当前源码构建，避免生产服务器意外现场编译。公开版本可从 [GitHub Releases](https://github.com/YouRen1320/qzone-archive-web/releases) 匿名下载带 SHA-256 校验的 Linux x86_64 镜像包，不依赖 GHCR 登录。

生产部署必须恢复 HTTPS 和安全 Cookie。完整步骤见 [部署手册](docs/deployment.md)。

## 源码开发

前端使用 Node.js 22.12 或更新的 22.x 版本，与 CI 和容器保持一致。

```bash
cd frontend
npm ci
npm test
npm run build
```

后端需要 Rust 1.88+：

```bash
cd backend
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked --all-targets
```

测试覆盖范围、当前核验结果和仍需人工执行的上线门禁见[验证说明](docs/testing.md)。自动化测试不会请求 QQ 接口，也不包含真实账号数据。

## 运行边界与风险

- QQ 可能限制云服务器 IP、返回 HTTP 500、触发风控或改变非公开接口。
- 页面可以关闭，排队和运行会在服务器继续；自动暂停后需重新扫码，才会重新加入队列并从断点继续。
- 任务运行时，服务器进程内存中必须临时持有该任务的 QQ Cookie；无法接受这一点时，请使用本地工具。
- 同一手机扫码依赖 QQ 的相册识别能力，需要以真实设备为准。
- 中国大陆服务器公开提供网站前，应自行完成备案、隐私说明和适用的合规检查。
- 仅可归档本人拥有或已经获得明确授权的数据，不得用于绕过权限或批量采集他人数据。

## 上游与许可

登录、互动分页和归档数据结构的一部分基于 [Gaoshu705/QzoneArchive](https://github.com/Gaoshu705/QzoneArchive) 适配。上游官方源码仅以上述仓库为准；请勿从来历不明的第三方地址下载安装包。

本项目依据 [GNU GPL v3](LICENSE) 开源，改编说明见 [NOTICE](NOTICE)。项目与腾讯、QQ、QQ 空间不存在隶属、授权或合作关系。

**如果 QzoneArchive 帮到了你，欢迎前往[上游官方仓库](https://github.com/Gaoshu705/QzoneArchive)手动点一个 Star，让更多需要备份 QQ 空间的人找到它。**

## 参与贡献

请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 和 [SECURITY.md](SECURITY.md)。公开 Issue 中严禁提交 QQ Cookie、登录二维码、未脱敏的 QQ 号或真实归档内容。
