# Cosmic Star Heroine 简体中文汉化 v0.9.0

非官方简体中文汉化补丁（预发行）。需要已购买并安装正版游戏；不包含完整游戏。

## 下载

- [汉化安装包（ZIP）](https://github.com/newbility/Cosmic_Star_Heroine_CN/releases/download/v0.9.0/CSH-CN-v0.9.0.zip) — 13.97 MiB
- [SHA-256 校验文件](https://github.com/newbility/Cosmic_Star_Heroine_CN/releases/download/v0.9.0/CSH-CN-v0.9.0.zip.sha256)
- [Release 发布页](https://github.com/newbility/Cosmic_Star_Heroine_CN/releases/tag/v0.9.0)

适配基线：Steam Windows，BuildID 3033430，Unity 5.6.6f2 / Mono。其他发行平台、系统及版本未实际验证。

## 安装、恢复及升级

1. 退出游戏，暂停平台更新、文件校验和其他补丁操作。
2. 完整解压 ZIP，运行 CSH-CN-Installer.exe（Windows .NET Framework 4.x，安装器未签名）。
3. 浏览选择或手动输入含 CSH.exe 的游戏目录，点击“检查状态”，再点击“安装汉化”。
4. 安装成功后从原游戏平台正常启动。
5. 恢复时退出游戏，使用同一安装器的“恢复原版”。升级前请用旧版安装器恢复，再安装新版。恢复后保留备份；确认不需要后再自行处理。第三方修改、未知事务、损坏备份不会被盲目覆盖。

安装器按必要源文件和运行依赖判定兼容性，不依赖单独的版本号或无关文件。21项差分与9项运行依赖需验证；未知资源版本可主动勾选“尝试强制安装”，但仍需通过安全试构建、输出哈希、空间、备份与事务校验。失败拒绝提交；未知版本可能漏译、启动失败或与存档不兼容。点击“导出日志”可获取兼容报告。

- ZIP 下载大小：13.97 MiB
- 差分载荷：13.76 MiB
- 原文件备份：110.79 MiB
- 游戏文件净增长：10.54 MiB
- 安装后新增空间（含本次备份，不含 ZIP/历史备份）：约 121.32 MiB；预检临时空间约 296.11 MiB。保留历史备份会增加占用。

## 汉化内容

剧情对白、教程、角色名、主菜单及设置、装备、技能、道具、战斗及结算、敌人资料、地点与章节、终端和特工名录、既有播片和 Talk Back 原生歌词字幕。采用 Fusion Pixel Font 10px/12px Monospaced zh-Hans，并使用 GNU Unifont 18.0.02 的补充字形。修复中文换行、字体、菜单对齐、战斗显示与等级箭头重叠；名录中确认的剧情/辅助角色姓名汉化，其余未确认姓名保留英文。其他音频与全量地图文字未逐一实机覆盖。

## 验证范围

- 项目维护者完成隔离汉化 QA 手动验收，未反馈新的阻断问题。
- 21/21 差分源解码、输出长度和 SHA-256 校验通过；最终 ZIP 解包后 31/31 文件系统与 7/7 GUI 检查通过（合成目录、真实控件消息，非真实平台启动）。
- 覆盖目录输入、预选目录浏览确认、安装、状态、重复安装拒绝、恢复、模拟中断、未知差分拒绝、坏载荷及第三方修改保护。
- 保留原版平台身份、Steam 初始化及默认存档路径；正式 Steam 入口、双向存档读写和云存档同步未实际验证，其他平台、完整剧情分支和所有分辨率亦未逐一实测。建议备份玩家数据后使用。
- 发现问题请在 [Issues](https://github.com/newbility/Cosmic_Star_Heroine_CN/issues) 提供游戏版本、具体场景和导出的日志（请勿附账号或私人存档信息）。

## 实机截图

以下是当前隔离汉化 QA 的实际游戏截图（不是正式 Steam 启动截图）。

![01-title](screenshots/01-title.png)

![02-load-game](screenshots/02-load-game.png)

![03-character-directory](screenshots/03-character-directory.png)

![04-character-directory](screenshots/04-character-directory.png)

## 版权及免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有；中文译文采用 CC BY-NC-SA 4.0（https://creativecommons.org/licenses/by-nc-sa/4.0/）；字体使用 Fusion Pixel Font 10px/12px Monospaced zh-Hans 与 GNU Unifont 18.0.02（栅格衍生字形），遵循各自附带许可证（SIL OFL 1.1 等，见 licenses）。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。

授权范围仅为本项目原创中文译文，不改变原游戏版权及第三方组件许可证。参见 [中文译文许可](LICENSE-TRANSLATION.md)，包内 licenses 提供字体及 xdelta3 的许可证和来源说明。
