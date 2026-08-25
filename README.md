# Guise Reborn

[![Version](https://img.shields.io/github/v/release/Xposed-Modules-Repo/com.houvven.guise?display_name=release&style=flat-square&label=version)](https://github.com/Xposed-Modules-Repo/com.houvven.guise/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/com.houvven.guise/total?style=flat-square&label=downloads)](https://github.com/Xposed-Modules-Repo/com.houvven.guise/releases)
[![Release date](https://img.shields.io/github/release-date/Xposed-Modules-Repo/com.houvven.guise?style=flat-square)](https://github.com/Xposed-Modules-Repo/com.houvven.guise/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/daxiaamu/Guise_Reborn)
[![Target API](https://img.shields.io/badge/target_API-37-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/daxiaamu/Guise_Reborn)
[![Modern Xposed API](https://img.shields.io/badge/Modern_Xposed_API-102-5C6BC0?style=flat-square)](https://github.com/libxposed/api)
[![ABI](https://img.shields.io/badge/ABI-arm64--v8a-607D8B?style=flat-square)](https://github.com/Xposed-Modules-Repo/com.houvven.guise/releases/latest)
[![License](https://img.shields.io/github/license/daxiaamu/Guise_Reborn?style=flat-square)](https://github.com/daxiaamu/Guise_Reborn/blob/main/LICENSE)
[![Android CI](https://img.shields.io/github/actions/workflow/status/daxiaamu/Guise_Reborn/android.yml?branch=main&style=flat-square&label=build)](https://github.com/daxiaamu/Guise_Reborn/actions/workflows/android.yml)
[![Issues](https://img.shields.io/github/issues/daxiaamu/Guise_Reborn?style=flat-square)](https://github.com/daxiaamu/Guise_Reborn/issues)
[![Source](https://img.shields.io/badge/source-daxiaamu%2FGuise__Reborn-181717?style=flat-square&logo=github)](https://github.com/daxiaamu/Guise_Reborn)

Guise Reborn 是 Guise 的社区维护续作，是一个面向 **LSPosed / Modern Xposed** 的按应用运行环境伪装模块。它只对用户在 Guise 中明确勾选并同步到 LSPosed 作用域的目标应用生效。

> 机场推荐：[白月光，稳定高速](https://www.sibker.com/register?invite_code=2XQR1UUz)

> 本仓库仅用于 LSPosed 模块发布，不存放源代码。源代码、完整文档与开发历史请访问 [daxiaamu/Guise_Reborn](https://github.com/daxiaamu/Guise_Reborn)。

## 主要功能

- 设备与系统：品牌、制造商、型号、设备、产品、主板、硬件、Build ID、Fingerprint、Android 版本、SDK 和显示密度。
- 机型目录：内置 26 个品牌与 8,533 个可选型号，区分界面显示名与实际 Build 品牌/制造商值。
- 唯一标识：Android ID、IMEI、手机号及应用版本信息。
- 网络环境：网络类型、Wi-Fi SSID/BSSID/MAC、SIM 运营商、国家代码和多种蜂窝网络字段。
- 位置相关：经纬度、随机偏移、Wi-Fi 定位信息隐藏、基站定位信息隐藏、LAC/CID。
- 其他环境：语言、时区、电量和允许强制截图。
- 空白通行证：联系人、图片、视频、音频及应用可见性过滤。
- 模板系统：通用/应用专属模板、默认模板、批量选择、覆盖确认和作用域同步；支持通过 JSON 文件、HTTPS URL、相机扫码或相册二维码导入，并可导出 JSON 与二维码。
- 现代界面：Jetpack Compose、Material 3、Monet 动态取色、深浅色主题和预测性返回手势。
- 更新系统：GitHub 更新检查、多 CDN 回退、忽略版本、下载进度及可用时的 ROOT 静默安装。

## 兼容性

| 项目 | 支持情况 |
|---|---|
| Android | Android 10（API 29）及以上 |
| 目标 API | API 37 / Android 17 |
| Xposed API | Modern Xposed API 102 |
| 架构 | arm64-v8a |
| 框架 | LSPosed 或兼容 Modern Xposed API 的框架 |

不同 Android 版本、厂商 ROM、应用实现和应用分身机制可能使用不同 API，实际覆盖结果请以目标设备测试为准。

## 安装与使用

1. 从本仓库的 [Releases](https://github.com/Xposed-Modules-Repo/com.houvven.guise/releases/latest) 下载并安装最新版 APK。
2. 在 LSPosed 中启用 Guise；桌面图标隐藏后仍可从 LSPosed 模块页面进入。
3. 在 Guise 应用列表中勾选目标应用。该勾选状态会同步为 LSPosed 作用域。
4. 配置需要修改的项目并保存，然后按提示停止或重新启动目标应用。
5. 建议使用 [Guise Test](https://github.com/daxiaamu/Guise_Reborn/releases?q=guise-test) 作为靶应用查看 Android API 的实际返回值。

## 功能边界

- Guise 修改的是目标应用进程中 Android API 的返回结果，不会改变系统全局设置或其他应用的数据。
- 制造商留空时不 Hook `Build.MANUFACTURER`，目标应用继续读取设备原始值。
- 坐标修改不覆盖 IP 定位、厂商私有接口、原生私有通道或远程服务推断。
- Wi-Fi 信息隐藏优先于自定义 SSID/BSSID/MAC；基站信息隐藏优先于 LAC/CID。
- “允许强制截图”不保证绕过 DRM 或硬件保护内容。
- 对敏感标识进行主动伪装可能形成与系统权限策略不同的返回结果，请按实际需要谨慎启用。

## 链接

- **源代码与完整说明**：[daxiaamu/Guise_Reborn](https://github.com/daxiaamu/Guise_Reborn)
- **Bug 反馈与功能建议**：[提交 Issue](https://github.com/daxiaamu/Guise_Reborn/issues)
- **Guise Releases**：[正式版与预发布版](https://github.com/daxiaamu/Guise_Reborn/releases)
- **Guise Test**：[靶应用 Release](https://github.com/daxiaamu/Guise_Reborn/releases?q=guise-test)
- **原作者项目**：[Houvven/Guise](https://github.com/Houvven/Guise)

## 许可证

Guise Reborn 采用 [GNU General Public License v3.0](https://github.com/daxiaamu/Guise_Reborn/blob/main/LICENSE)。