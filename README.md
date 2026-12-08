# HD2 Integrated Armor System

HD2 综合护甲系统的版本更新仓库。

当前版本：**2.0.0**

安装包发布在 [Releases](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases)

[2.0.0 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.0/HD2-IAS_2.0.0_Setup_x64.exe) · [2.0.0 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.0/HD2-IAS_2.0.0_Offline_Update.zip)

HD2 综合护甲系统 2.0.0

【护甲与幻化】
IAS 2.0 使用游戏自带的 Lua 5.1。护甲幻化、物理和 F4 面板可独立运行。按 F4 即可选择已部署的 Mod 外观，选「实际装备」可恢复当前穿戴的护甲。
优化了跑步和冲刺时的武器握持，以及头发、衣物和饰品的物理碰撞计算，减少角色移动时的重复运算。

【旧 Mod 转换】
只想穿非 IAS 老 Mod 替换的那套护甲，可以继续在 Mod 管理器中直接使用。想把它的外观用到其他护甲上，再用客户端转换。带配套 IAS 骨骼包的模型也支持批量转换。
如果转换成功，但切换到该模型后游戏明显卡顿，可能是原 Mod 的物理碰撞配置开销过高。请等待原作者优化模型，再用更新后的模型包重新转换。

【安装与升级】
安装客户端后，在「游戏与前置」按自己的配置选择「不用 MDL」或「使用 MDL」。把生成的引导包导入 Mod 管理器，启用并部署。已使用 IAS 2.0 的玩家请替换旧引导包，已有的 2.0 模型包可继续使用。
DLSS5 是可选的注入式组件。需要时在「DLSS 管理」安装，并按页面说明生成、部署专用启动包。

## 1.6 系列历史版本

[1.6.5 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V1.6.5/HD2-Integrated-Armor-System-Setup.1.6.5.exe) · [1.6.5 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V1.6.5/HD2IAS-1.6.5-offline-update.zip)

## HD2 综合护甲系统 1.6.5 更新日志

【本次修订】
- 修复大型护甲库在初始化 F4 面板时遇到本地元数据容量上限的问题。
- 修复窗口模式下切换焦点或重建游戏窗口后 F4 可能失效的问题。
- 改进 MDL3 前置识别，下载链接旁新增安装教程。

退出游戏，在客户端重新部署护甲系统。
重新生成系统 data 包，在 Arsenal 中替换旧包并部署。

上一版下载

[1.6.4 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V1.6.4/HD2-Integrated-Armor-System-Setup.1.6.4.exe) · [1.6.4 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V1.6.4/HD2IAS-1.6.4-offline-update.zip)

## HD2 综合护甲系统 1.6.4 更新日志

【此版本为旧路线的最终功能更新版本，优化已接近极限，后续当前路线只会再修复小bug，大部分精力将推进研发不依赖任何外接与注入的纯patch IAS路线】

### 动作与性能

- 核心性能优化更新：在 F4 面板的「综合优化」中，可以把自身第三人称姿态修正频率调到 15–60 Hz，默认 30 Hz+运动插帧。局内调整即时生效并自动保存。这个数值表示每秒修正姿态的次数，游戏本身可以超过 60 FPS。
- 修正频率越高，动作越流畅，游戏帧率可能越低。调低修正频率可以减轻 CPU 负担、提高游戏帧率，但走路和挂件摆动可能略有卡顿。开启「运动插帧」可以缓解这种卡顿。默认设置下30帧修正加开启插帧可以让幻化帧数损失降到10帧左右
- 运动插帧覆盖步态和 Mod 自定义物理。头发、饰品等挂件在两次物理修正之间最多补三个中间姿态。优化了骨骼的重复读取、写入和部件刷新，静止部件会跳过多余的更新。
- 队友默认使用原有外观。在角色库为队友指定 Mod 后，该队友的姿态按 20 Hz 修正，队友运动插帧可以单独开关。

### 面板与图形组件

- 彻底剥离了系统与reshade的联系。F4 使用游戏原生面板。幻化、预设和姿态修正可以独立运行。需要 DLSS 组件或隐藏披风时，可在客户端的「DLSS 管理」页选装 ReShade。
- 修复了部分新护甲导入时缺少资源的问题，并改进了 ReShade 在 DX11 多设备环境下的兼容性。
- 修复设置保存失败。当前用户配置目录拒绝写入时，设置会自动保存到该用户的备用目录。安装器自动补齐组件证书，工具页保留手动安装入口。
- 修复空配置导致设置无法保存的问题，优先恢复已有的旧配置。选择文件夹支持管理员模式；系统对话框出错时可以直接输入路径。组件解压遇到临时目录拒绝访问时会自动改用客户端的临时目录。

### 升级说明

- 使用 MDL3 前置，系统 data 包继续手动导入
- 安装时自动安装证书（因此会申请UAC）

[历次更新日志](UPDATE_HISTORY.txt)

特别鸣谢：MDL作者提供的系统生效方案
