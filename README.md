# HHUCampusAutoLogin · 河海大学校园网自动登录工具

[下载 Windows 版](https://github.com/body-heat-98-7/HHUCampusAutoLogin/releases/latest) · [安装向导截图](docs/setup-wizard.png) · [用户反馈报告](docs/user-feedback.pdf) · [English overview](README.en.md)

HHUCampusAutoLogin 是一款适用于 Windows 的河海大学校园网自动登录工具。登录 Windows、网络中断后恢复或从手机热点切回校园 Wi-Fi 时，工具会检查连接状态，并在需要时使用本人的校园网账号完成认证。

这是学生个人项目，适配河海大学锐捷 RG-SAM+ ePortal。Windows 可执行版无需安装 Python、浏览器驱动或额外插件。程序由计划任务按需启动，检查完成后退出。

## 快速安装

适用于 **Windows 10 / 11（x64）**。首次使用前，请在 Windows 中连接并保存校园 Wi-Fi，确认自己能通过学校认证页面正常登录。

> **安装前请了解**：程序会在当前 Windows 用户下创建计划任务。运行时，如果确认本地手动代理已失效，程序可能自动关闭该设置。认证使用 HTTP，密码的本地加密不提供传输加密。请先阅读下方的[网络行为与账号安全](#网络行为与账号安全)。

1. 打开 [最新发布页](https://github.com/body-heat-98-7/HHUCampusAutoLogin/releases/latest)，在 **Assets** 中选择文件名以 `-windows-x64.zip` 结尾的安装包。GitHub 的 **Code → Download ZIP** 下载的是源码，不含可执行文件。
2. 将压缩包**完整解压**到当前用户可写、准备长期保留的文件夹，例如 `文档\HHUCampusAutoLogin`。请勿直接在压缩包中运行。
3. 使用平时登录 Windows 的账号双击 `install.cmd`，按提示填写学号、密码并选择与校园网登录页一致的服务。学校未调整认证地址时，门户设置保留默认值。
4. 等待计划任务创建和首次试运行结束。若提示未完成，请查看窗口提示和安装目录下的 `logs\auto_login.log`。

请保留整个安装目录，包括用于配置和手动操作的 `HHUCampusAutoLogin.exe`，以及供计划任务调用的 `HHUCampusAutoLogin-background.exe`。后台程序无需手动打开。

## 什么时候会自动连接？

程序在登录 Windows、发生网络连接事件以及定时巡检时检查网络，默认巡检间隔为 **2 分钟**。自动流程优先检查代理状态。

| 当前情况 | 自动流程的处理方式 |
| --- | --- |
| 代理可能正在使用，或代理状态无法确认 | 跳过本次自动连接和认证，返回退出码 `3` |
| 已连接手机热点或其他 Wi-Fi | 保留现有连接，不主动切换到校园网 |
| 热点已断开，确认没有连接 Wi-Fi | 尝试连接 Windows 已保存的校园 Wi-Fi |
| 已连接校园 Wi-Fi，但仍使用其他网络的地址 | 尝试重新获取 IP 地址，再检查网络状态 |
| 已识别校园网，认证已过期 | 获取当前连接的认证参数，尝试重新登录 |
| 网络正常 | 无需重复登录。有可用的会话记录时，尝试续期 |

**Windows 自带的自动连接独立运行。** 如果希望由本工具决定何时连接，请保留已保存的校园 Wi-Fi 配置，并在 Windows 中取消该网络的“自动连接”。程序不会主动断开已有连接。

## 网络行为与账号安全

- **系统代理**：除 `setup` 和 `uninstall` 外，程序启动时会检查失效的手动代理，执行 `check` 时也一样。仅在未检测到代理内核、配置指向本机且所有相关端口均确认没有监听时，才会关闭 Windows 手动代理。远程地址、超时或无法识别的配置会保留。
- **本地凭据**：Windows 下默认使用当前用户的 DPAPI 保护密码。配置后请检查 `password_scheme`，其中 `plain` 表示明文保存。请勿分享已配置的安装目录、`config.json`、会话缓存或未经脱敏的日志。
- **认证传输**：当前实现通过 HTTP 向配置的门户提交认证请求。请确认连接的是学校提供的网络，核实认证地址后再使用。请勿将其他服务的密码用于校园网。
- **使用范围**：请仅使用本人账号，遵守学校网络使用规定。本工具自动完成常规门户登录，仍需有效账号和网络使用权限。

## 同学使用反馈

我主要通过 U 盘向同学分享这个工具。在回收的 **30 份匿名纸质问卷**中，27 人（90%）表示几乎每天使用，30 人对整体体验选择了“满意”或“很满意”。统计仅反映这批受访者的体验。

[查看中英文报告及各项功能评价（PDF）](docs/user-feedback.pdf)

## 常见问题

先用记事本打开安装目录下的 `logs\auto_login.log`，对照问题发生的时间查看最近几行。若要反馈问题，请一并说明 Windows 版本、工具版本和当时连接的网络类型，并隐去个人信息。

| 现象或日志提示 | 建议先检查 |
| --- | --- |
| 开机后未连接校园网 | 确认 Windows 已保存目标 Wi-Fi、当前没有连接其他热点，并查看日志是否提示代理可能在用。等待下一轮巡检，或运行下方的 `boot` 命令。 |
| 设备未注册 | 使用浏览器打开学校认证页面，按学校提示完成首次登录或设备登记，再重试。 |
| 服务名不对、账号或密码错误 | 先确认能手动登录，再运行 `install.cmd` 更新账号和运营商。 |
| 拿不到 `queryString` | 检查连接的 Wi-Fi、门户地址和网络状态。打开浏览器确认能否进入学校认证页。 |
| 从热点切回校园网后无法上网 | 等待系统重新获取 IP 地址。若仍未恢复，断开并重新连接校园 Wi-Fi，检查是否需要手动认证。 |
| 即时通讯可用，浏览器打不开网页 | 分别检查校园网认证状态、Windows“设置 → 网络和 Internet → 代理”中的手动代理设置，以及域名解析情况。仅凭这一现象无法确定原因。 |
| 没有新的日志 | 检查计划任务是否存在、程序路径是否有效、当前用户是否有目录写入权限。正常在线时部分信息仅在调试模式下显示。 |

### 无线网络频繁断开

先区分 Wi-Fi 连接中断和门户认证过期。如果 Wi-Fi 图标也显示断开，可在 Windows 事件查看器中查看 `Microsoft-Windows-WLAN-AutoConfig` 日志，结合断开原因排查网卡驱动和电源管理。

若问题常在待机后出现，可在“设备管理器 → 网络适配器 → 无线网卡 → 属性 → 电源管理”中记录原设置，再尝试取消“允许计算机关闭此设备以节约电源”。部分设备没有该选项。此调整可能增加耗电量，若无改善可恢复原设置。工具不会自动修改电源策略。

## 更新配置、升级与卸载

- **更换账号、密码或运营商**：重新运行 `install.cmd`。如果只需更新配置，也可以在安装目录中执行 `.\HHUCampusAutoLogin.exe setup`。
- **更换校区**：先确认校园 Wi-Fi 名称和认证页面列出的服务。只有配置与当前网络不一致时才需要调整。运营商名称可能带有校区字样，请以实际登录页为准。
- **移动或升级**：在新目录中重新运行 `install.cmd`，使计划任务指向正确的程序路径。
- **卸载**：双击 `uninstall.cmd`，确认计划任务已删除。卸载程序会保留本地配置。如不再使用，请自行删除包含账号配置和日志的安装目录。

## 从源码运行

请先安装 Git 和 Python 3.8 或更高版本。脚本运行时仅依赖 Python 标准库。

```powershell
git clone https://github.com/body-heat-98-7/HHUCampusAutoLogin.git
cd HHUCampusAutoLogin
python auto_login.py setup
python auto_login.py install
```

也可以在装有 Python 的电脑上双击源码目录中的 `install.cmd`。

### 常用命令

在安装目录打开 PowerShell。使用源码时，将下表中的 `.\HHUCampusAutoLogin.exe` 替换为 `python auto_login.py`。

| 命令 | 用途 |
| --- | --- |
| `.\HHUCampusAutoLogin.exe` | 执行一次常规巡检 |
| `.\HHUCampusAutoLogin.exe check` | 检查网络状态，不提交认证。启动时仍可能清理已失效的本地代理 |
| `.\HHUCampusAutoLogin.exe boot` | 立即执行一次开机连接与认证流程 |
| `.\HHUCampusAutoLogin.exe setup` | 更新账号、密码及服务配置 |
| `.\HHUCampusAutoLogin.exe install` | 安装或更新计划任务 |
| `.\HHUCampusAutoLogin.exe uninstall` | 删除计划任务，保留配置 |
| `.\HHUCampusAutoLogin.exe logout` | 主动下线，会中断当前校园网会话 |

需要排查问题时可追加 `--verbose` 输出调试日志。`--force` 用于强制重新认证，会改变常规巡检流程，日常使用无需添加。

### 配置参考

`setup` 会生成 `config.json`。字段示例见 [config.example.json](config.example.json)。

| 字段 | 默认值或用途 |
| --- | --- |
| `portal_host` | 门户域名，默认 `eportal.hhu.edu.cn` |
| `portal_ip` | 门户 IP，默认 `10.96.0.155` |
| `campus_ip_prefix` | 校园网段前缀，默认 `10.` |
| `campus_ssid` | 校园 Wi-Fi 名称，默认 `Hohai University` |
| `username` | 本人学号 |
| `password`、`password_scheme` | 密码及其保存方式 |
| `service` | 认证服务，例如 `校园外网服务(out-campus NET)`、`中国移动(CMCC NET)`、`中国电信(常州)`、`中国联通(常州)` |
| `interval_minutes` | 巡检间隔，默认 `2` 分钟。修改后请重新安装计划任务 |

### 工作原理

校园网认证过期时，网络探测请求可能收到门户跳转页。程序检查探测端点是否返回预期的 HTTP 204，避免将返回 HTTP 200 的登录页误判为已联网。需要认证时，程序从当前门户跳转信息中提取 `queryString`。该参数与当前连接有关，切换接入点或 IP 地址变化后需要重新获取。

实现细节见 [auto_login.py](auto_login.py)，测试用例见 [tests](tests/)。

## 开发与许可

开发过程中使用了 AI 辅助工具，并参考了前人公开的校园网登录项目。感谢提供使用反馈的河海同学。

[MIT 许可证](LICENSE) · [第三方项目及许可说明](THIRD_PARTY_NOTICES.txt)
