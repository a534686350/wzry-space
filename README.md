# 王者荣耀空间 · 雷达运营版

雷达**运营版**完整工程：网页前后台 + PHP API + WebSocket 服务部署脚本 + 安卓悬浮窗 APP 源码，
带云服务器一键部署、APK 自动打包发布、GitHub / Gitee 双远端同步。

> 只要纯源码、想快速起一套能跑的雷达站？看 **[wzry](https://github.com/a534686350/wzry)**。
> 本仓库是**运营向**的完整工程：包含发布包、打包脚本、部署器和工作记录。

---

## 和 wzry 仓库的区别

| | [wzry](https://github.com/a534686350/wzry) | 本仓库 wzry-space |
|---|---|---|
| 定位 | 干净源码，三套后端实现 | 运营版工程，含发布包与自动化 |
| 后端 | Python 中转 / Java(Netty) / PHP | PHP API + WebSocket 服务 |
| 网页 | 新版 dist（Vue 打包） | 网页前后台（含管理后台） |
| APP | 成品 APK | **APP 源码 + 打包脚本**（含签名配置） |
| 部署 | `install.sh` | 云服务器一键脚本 + 图形化部署器 |
| 同步 | — | GitHub / Gitee 双远端自动同步 |

---

## 架构

```
                    ┌──────────────────────────────┐
   浏览器 ──80/443──>│  网页前后台/（PHP 站点 + API） │
                    │   ├─ 前台：房间列表 / 战术地图 │
                    │   └─ 后台：卡密 / 公告 / 配置  │
                    └───────────┬──────────────────┘
                                │ WS
                    ┌───────────▼──────────────────┐
   APP（悬浮窗）────>│  WebSocket 服务（数据中转）    │
                    └───────────┬──────────────────┘
                                │ TCP 上报
                         采集端 / 客户端
```

---

## 目录

| 路径 | 内容 |
|---|---|
| `网页前后台/` | 可部署的网站发布包：后台、API、静态资源、APK 下载目录 |
| `网页源码/` | 网页源文件（开发用） |
| `APP/` | Android 开发与部署工作目录 |
| `APP/wzry_overlay_apk/` | 悬浮窗 APP 源码与打包脚本（`yuanma/` 为工程目录） |
| `scripts/` | 服务端脚本，含 `cloud-install.sh` 云服务器一键安装 |
| `一键部署器/` | 图形化部署工具 |
| `数据远程端/` | 远程数据源对接 |
| `图标/` | 应用图标与站点图标 |
| `工作记录/` | 版本变更、排障记录 |
| `CLOUD_INSTALL.md` | 云服务器部署完整教程 |
| `INSTALL_COMMANDS.md` | 常用安装命令速查 |
| `REMOTE_UPDATE.md` | 远程更新机制说明 |
| `sync-remotes.ps1` | GitHub / Gitee 双远端同步脚本 |
| `build-apk-gui.bat` | 图形化打包入口 |

---

## 快速开始

### 1. 云服务器一键搭建

```bash
# 脚本：scripts/cloud-install.sh，完整教程见 CLOUD_INSTALL.md
bash scripts/cloud-install.sh
```

装完会得到：网页地址、后台地址、数据 WS 端口。**云安全组要放行对应端口**。

### 2. 手动部署

```bash
# 1) 网页包传到站点根目录
#    把 网页前后台/ 内容铺到 /www/wwwroot/你的站点/
# 2) 配置 PHP 站点（PHP 8.x）+ 数据库
# 3) 启动 WebSocket 服务
# 4) 后台登录，生成卡密、改公告
```

### 3. 打包发布 APP

Windows PowerShell：

```powershell
powershell -ExecutionPolicy Bypass -File "APP\wzry_overlay_apk\build-and-publish-release.ps1"
```

产物自动复制到：

```text
网页前后台/apk/ALinRadar-v6.1.11.apk
```

### 4. 双远端同步（GitHub + Gitee）

```powershell
# 普通同步
powershell -ExecutionPolicy Bypass -File ".\sync-remotes.ps1" -CommitMessage "Update release"

# 打包 + 提交 + 同步一步到位
powershell -ExecutionPolicy Bypass -File ".\sync-remotes.ps1" -BuildApk -CommitMessage "Release v6.1.12"
```

脚本先推 Gitee 再推 GitHub；GitHub 普通 `git push` 因网络失败时，会自动改用 GitHub Git Data API 同步。

---

## 敏感配置（不进 Git）

以下文件请在服务器或本机自行创建：

- `APP/auth/config.php`
- `网页前后台/auth/config.php`
- `APP/wzry_overlay_apk/yuanma/config.php`
- `APP/wzry_overlay_apk/keystore.properties`
- `APP/wzry_overlay_apk/*.keystore`

Android 签名：复制 `APP/wzry_overlay_apk/keystore.properties.example` → `keystore.properties` 后填自己的 keystore 信息。

---

## 常见问题

**Q：网页能开但房间列表是 0？**
A：房间由客户端/采集端上报填充，服务端不自己抓。确认上报端口已放行、采集端在推。

**Q：APP 装好连不上？**
A：端口要和网页分开（网页走 80/443，数据走独立端口）；云安全组放行数据端口；APP 里填服务器 IP 或域名。

**Q：同步到 GitHub 老是失败？**
A：用 `sync-remotes.ps1`，它会在 `git push` 失败时自动走 Git Data API。

**Q：APK 打包报签名错误？**
A：检查 `keystore.properties` 是否存在且路径、密码正确；keystore 文件不要提交到仓库。

---

## 说明

- 所有账号、密钥、服务器地址均为占位符，部署时填自己的。
- 仅用于学习与自建服务，请遵守平台协议与当地法律法规。
