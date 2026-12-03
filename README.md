<div align="center">

<img src="https://aka.doubaocdn.com/s/PTF46AzjlX" width="112" alt="速云 Logo" />

# 速云 · Suyun

**Windows 双品牌桌面客户端**

一个 App，两套完全独立的账号、订阅、内核与 TUN

[下载最新版](https://github.com/yunhuaix/suyun-/releases/latest) · [更新日志](https://github.com/yunhuaix/suyun-/releases) · [问题反馈](https://github.com/yunhuaix/suyun-/issues)

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0aa66f?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.4.20-0aa66f?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-5b8def?style=flat-square)

</div>

## 速云是什么

速云是一个面向 Windows x64 的双品牌桌面客户端。同一个 App 内提供两个互相独立的品牌空间：

- **速（绿色）**：接入 vgvg.vg，支持账号登录或粘贴 Clash 订阅。
- **云（蓝色）**：接入猫猫云，支持账号密码登录、自动读取账号订阅，也支持粘贴 Clash 订阅。

两个品牌的账号、订阅缓存、内核配置、本地端口和 TUN 网卡完全隔离；同一时间只允许一个品牌连接。切换品牌时先停止旧内核、恢复系统代理，再载入新品牌。

<img src="https://aka.doubaocdn.com/s/IBJ95KCRyO" width="820" alt="速云登录界面" />

## 主要功能

- **双品牌切换**：标题栏与设置页都能一键切换“速 / 云”
- **账号与订阅**：账号登录、订阅导入、流量与到期信息读取
- **节点管理**：列表、搜索、单节点切换、全部测速、自动选择最低延迟
- **连接模式**：规则 / 全局模式，一键连接与断开，自动设置并恢复 Windows 系统代理
- **TUN 模式**：默认关闭，按需开启；两个品牌使用不同网卡名
- **网页加速**：独立页面，10 个分组 / 56 个项目，可按组开启 Steam、GitHub、Twitch 等范围
- **自动更新**：软件内检查、下载、校验、安装；可选择补丁包或完整包，自动覆盖并重启
- **卸载清理**：只清理速云自己的数据、快捷方式、TUN 记录和用户数据，不碰其他 VPN

## 双品牌隔离

| | 速（绿色） | 云（蓝色） |
| --- | --- | --- |
| 接入 | vgvg.vg 账号 / Clash 订阅 | 猫猫云账号 / Clash 订阅 |
| 数据目录 | `%APPDATA%\云速` | `%APPDATA%\云速\brands\maomao` |
| 本地端口 | mixed 17890 / API 19090 | mixed 18890 / API 20090 |
| TUN 网卡 | `YiyuanTun` | `MaomaoTun` |

## 自动更新

从 1.4.17 起支持软件内自动替换；1.4.19 加入断点续传，1.4.20 修复安装链路：

- 更新卡片可选择「补丁包 · 只替换程序文件」或「完整包 · 全量覆盖」，默认推荐补丁
- 下载暂停 / 继续，断点续传；服务器不支持 Range 时自动重新下载
- 多更新源并发读取，按版本号选最高，避免备用 CDN 缓存旧清单
- 下载成功后清理旧版本 zip 与残留 `.part`
- 完整包镜像替换，旧版本多余文件一并清理
- 安装前备份，失败自动回滚，备份只保留最近一份
- 更新助手改由 `wscript.exe` 启动 VBS，脚本以 UTF-8 BOM 写盘，启动后写 `install-start.json` 做握手；失败时保持软件运行并提示，不再「退出后没反应」

<img src="https://aka.doubaocdn.com/s/P2VNHAhd8k" width="820" alt="下载暂停界面" />

## 下载

- [最新版本](https://github.com/yunhuaix/suyun-/releases/latest)
- 1.4.19 及更早 → 1.4.20：使用 `Suyun-v1.4.20-win64.zip`，退出速云后手动覆盖一次
- 从 1.4.20 起：可在更新卡片里选择补丁包或完整包，自动覆盖并重启
- 源码与完整更新日志见 Release 资产与发布说明

> 1.4.19 及更早版本的更新器存在缺陷（点击覆盖更新后会退出但不替换、不重启），应用内无法完成这次升级，必须先手动覆盖一次完整包；从 1.4.20 起恢复正常。

## 安全与隐私

- 不内置节点，不绕过登录，不转发、不转卖账号或订阅
- 登录令牌、订阅链接和缓存使用 Windows DPAPI（`safeStorage`）加密保存
- 不保存账号密码；密码只在本次 HTTPS 登录请求中使用
- 面板请求仅走 HTTPS；Electron 开启 `contextIsolation`、`sandbox`，关闭 `nodeIntegration`
- 退出登录 / 断开连接时恢复系统代理，清理运行配置

## 说明

本项目基于云速 1.3.0（作者 yunhuai，MIT 许可）改造。云品牌接入的猫猫云名称与图标仅用于识别所接入的服务，本客户端不是猫猫云官方客户端。请只使用你有权使用的服务。

## 致谢

Electron · mihomo · Clash · 云速 1.3.0
