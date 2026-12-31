# HD2 Integrated Armor System

HD2 综合护甲系统的版本更新仓库。

当前版本：**2.3.0**

[2.3.0 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.3.0/HD2-IAS_2.3.0_Setup_x64.exe) · [2.3.0 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.3.0/HD2-IAS_2.3.0_Offline_Update.zip)

角色跟随与物理
两种引导包的物理解算器均升级至 RC3.7.30。改善移动瞄准时突然换向造成的部件错位和握持偏移，减少换装、死亡和增援时的部件残留。修复异常姿态导致头盔物理中断的问题，降低骨骼跟随和物理采样开销。F4 新增「舰船移动防抖」开关。

装备挂点
装备 IAS 身体外观后，在 F4 打开「装备挂点」，即可实时调整背包、支援武器等 9 个挂点的位置和旋转。「1类支援武器」和「2类支援武器」可分别调整。可调整整个挂点，也可只调整当前收纳的装备。设置按角色自动保存，可随时恢复默认值。

性能设置
F4 新增「性能」页面，提供 7 个预设和自定义设置。默认使用「原始」，可按需调整姿态频率、位置跟随、手臂更新和附加物理。第三人称的三个实验档会关闭握持校正和附加物理，可能出现手部错位或动作不连贯。队友物理仍单独设置。

安装与更新
2.2.0 至 2.2.2 可直接更新至 2.3.0。2.1.0 至 2.1.3 请先升级至 2.2.0，或下载新版安装包。2.0.5 至 2.0.9 可依次经 2.1.0、2.2.0 升级，也可下载新版安装包。2.0.4 及更早版本请下载新版安装包。

更新后请重新生成「IAS 2.3.0 引导包」，在管理器中替换旧引导包，部署后重启游戏。两种引导包只启用一份，使用 MDL 的玩家请同时启用 MDL 3.6。已有 IAS 角色包和独立选装组件可继续使用。

<details>
<summary>历史版本与下载</summary>

## 2.2.2 历史版本

[2.2.2 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.2.2/HD2-IAS_2.2.2_Setup_x64.exe) · [2.2.2 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.2.2/HD2-IAS_2.2.2_Offline_Update.zip)

角色姿态同步
两种引导包的物理解算器均升级至 RC3.7.28。头部、身体和衣物现在共用同一帧的角色位置、朝向和挂点数据，改善移动时部件错位和跟随滞后。
个别部件读写异常时，系统会单独重试一次。即使重试失败，其他部件仍会继续同步，后续帧也会正常处理。

安装与更新
2.2.0 和 2.2.1 可直接更新至 2.2.2。2.1.0 至 2.1.3 请先升级至 2.2.0，或下载新版安装包。2.0.5 至 2.0.9 可依次经 2.1.0、2.2.0 升级，也可下载新版安装包。2.0.4 及更早版本请下载新版安装包。

更新后请重新生成「IAS 2.2.2 引导包」，在管理器中替换旧引导包，部署后重启游戏。两种引导包只启用一份，使用 MDL 的玩家请同时启用 MDL 3.6。已有 IAS 角色包和独立选装组件可继续使用。

## 2.2.1 历史版本

[2.2.1 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.2.1/HD2-IAS_2.2.1_Setup_x64.exe) · [2.2.1 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.2.1/HD2-IAS_2.2.1_Offline_Update.zip)

武器握持与配件
两种引导包均升级至 RC3.7.27。单手持枪时，空闲手臂会随动作自然摆动。改善走跑时手与握把错位、切枪时配件跟随异常和出舱时手臂姿势异常的问题。瞄准和开火时，枪口会逐步回到原版位置。
新增对部分新武器和配件的自动识别。游戏资源变化后会重新建立配件缓存。

引导包名称
引导包文件名和管理器中的默认名称现在随客户端版本更新。保存时自行改名，管理器也会显示对应名称。

安装与更新
2.2.0 可直接更新至 2.2.1。2.1.0 至 2.1.3 请先升级至 2.2.0，或下载新版安装包。2.0.5 至 2.0.9 可依次经 2.1.0、2.2.0 升级，也可下载新版安装包。2.0.4 及更早版本请下载新版安装包。

更新后请重新生成「IAS 2.2.1 引导包」，在管理器中替换旧引导包，部署后重启游戏。两种引导包只启用一份，使用 MDL 的玩家请同时启用 MDL 3.6。已有 IAS 角色包和独立选装组件可继续使用。

## 2.2.0 历史版本

[2.2.0 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.2.0/HD2-IAS_2.2.0_Setup_x64.exe) · [2.2.0 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.2.0/HD2-IAS_2.2.0_Offline_Update.zip)

队友幻化
在客户端「可选组件」生成「IAS 队友幻化」，与新版引导包和 IAS 角色一起启用。按 F10 选择队友，可单独换装、调整差分、恢复原装，或在队友加入和复活时随机换装。快捷键可在 F4 修改。效果仅自己可见。
队友物理默认关闭。开启后可选择简化物理，按 30 Hz 采样。队友姿态修正默认 30 Hz，可切换到 15 Hz、60 Hz 或每帧。以上设置不影响自己的角色。

死亡保留幻化
在 F4 打开「死亡保留幻化」，自己的角色阵亡后可保留当前外观。此功能默认关闭。开启后，阵亡满 10 秒或复活时会清理幻化，以先到者为准。关闭「复活清理尸体幻化」可改为定格保留，默认最多 5 具，可调整为 1 至 30 具。原版尸体消失或切换地图时，对应幻化一并清除。

头盔与持枪
修复 B-01 兜帽和 B-02 头盔识别错误。两种引导包均更新至 RC3.7.26，改在绘制前统一更新本机角色姿态、握持和物理，改善第三人称左右横移、走跑时手与枪偏离的问题。

安装与更新
按是否使用 MDL 重新生成一份引导包，在管理器中替换旧引导包，重新部署并重启游戏。使用 MDL 的玩家请同时启用 MDL 3.6。已有 IAS 角色包无需重新转换。队友幻化为独立选装组件，不需要时可只更新引导包。

2.1.0 至 2.1.3 可直接更新至 2.2.0，包含 2.1.1 线上物理更新版。2.0.x 不支持直接更新。2.0.5 至 2.0.9 可先升到 2.1.0 再更新，或直接下载新版安装包。2.0.4 及更早版本请下载新版安装包。

## 2.1.3 历史版本

[2.1.3 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.1.3/HD2-IAS_2.1.3_Setup_x64.exe) · [2.1.3 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.1.3/HD2-IAS_2.1.3_Offline_Update.zip)

F4 随机幻化
打开 F4，点击「随机幻化」，在「全部外观」中加入喜欢的角色，再打开总开关。可以分别开启「进入任务随机幻化」和「死亡复活随机幻化」。有其他可选外观时，会避开当前外观。
在「已加入」里可以移除角色。暂时停用的 Mod 会保留在列表里，抽选时自动跳过，重新启用后可继续参与。

独立装备挂点
两种引导包均更新至 RC3.7.25。支持按角色调整武器、背包、样本容器等装备的收纳位置和朝向，也支持为单件装备单独设置偏移。挂点由角色作者配置，未设置的部位沿用游戏原有位置。

安装与更新
更新后请打开客户端，按是否使用 MDL 重新生成对应的 IAS 2.1 引导包，在管理器里替换旧引导包，重新部署并重启游戏。已有 IAS 角色包无需重新转换。要使用自定义挂点，请安装作者提供的带挂点数据的角色包。
使用注入幻化的老 Mod 如果在移动时拉伸或破面，请改用「旧 Mod 转换」，停用原包，启用转换后的 ZIP 并重新部署。

2.1.0 至 2.1.2 可直接更新至 2.1.3。2.0.5 至 2.0.9 请先升至 2.1.0，或直接下载新版安装包。2.0.4 及更早版本请下载新版安装包。

## 2.1.2 历史版本

[2.1.2 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.1.2/HD2-IAS_2.1.2_Setup_x64.exe) · [2.1.2 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.1.2/HD2-IAS_2.1.2_Offline_Update.zip)

第三人称握持
修复使用幻化后晶刃匕偏离右手的问题，正握、反握、拔刀和收刀跟随游戏动作。改善部分 IAS 角色跑动时右手离开枪柄的问题。

F4 视角锁定
在「差分选择」右侧新增「视角锁定」开关，默认开启并记住选择。关闭后可立即转动镜头，鼠标仍可操作面板。锁定期间，部分游戏 UI 可能暂时偏移或跳动，可关闭锁定恢复。

物理解算
两种引导包均更新至 RC3.7.24。减少多个部件同时摆动时的重复计算，修复部分骨骼姿态更新异常。

安装与更新
更新后请打开客户端，按是否使用 MDL 重新生成对应的 IAS 2.1 引导包，在管理器里替换旧引导包，重新部署并重启游戏。已有 IAS 角色包无需重新转换，第一人称和注入幻化组件可继续使用。
使用注入幻化的老 Mod 如果在移动时拉伸或破面，请改用「旧 Mod 转换」，停用原包，启用转换后的 ZIP 并重新部署。

2.1.0 和 2.1.1 可直接更新至 2.1.2。2.0.5 至 2.0.9 请先升至 2.1.0，或直接下载新版安装包。2.0.4 及更早版本请下载新版安装包。

## 2.1.1 历史版本

[2.1.1 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.1.1/HD2-IAS_2.1.1_Setup_x64.exe) · [2.1.1 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.1.1/HD2-IAS_2.1.1_Offline_Update.zip)

老 Mod 免转换幻化
直接替换护甲模型的老 Mod 现在可以用原包幻化。在客户端「可选组件」页点击「生成注入幻化包」。将组件、老 Mod 原包和新版 IAS 引导包一起启用，部署后重启游戏。

按 F4 打开身体或头盔的外观列表。识别到的老 Mod 和 IAS 外观列在一起，老 Mod 带有「Mod ·」标记。幻化仅对自己的角色生效。若游戏尚未载入所需部件，面板会提示并恢复原选择。

形态键
F4 新增「形态键」。选择支持形态键的角色后，可以调整表情等细节。可调项和范围由当前模型决定，设置按角色保存。支持自动眨眼的角色还可调整眨眼间隔和时长。

面板镜头固定
打开 F4 面板后，镜头会自动固定，方便观察角色外观、微调表情。此时部分游戏 UI 可能会暂时偏移或跳动，属于正常现象。关闭面板后即可恢复视角控制。

物理解算
引导包更新至 RC3.7.22，优化了动态碰撞和布条摆动。已有模型无需重新转换。

安装与更新
第一人称组件也移到了「可选组件」页，仍可独立安装。
更新后请打开客户端，根据是否使用 MDL 生成对应的 RC3.7.22 引导包，在管理器中替换旧引导包并重新部署。

2.1.0 可直接更新至 2.1.1。2.0.5 至 2.0.9 请先升至 2.1.0，或直接下载新版安装包。2.0.4 及更早版本请下载新版安装包。

## 2.1.0 历史版本

[2.1.0 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.1.0/HD2-IAS_2.1.0_Setup_x64.exe) · [2.1.0 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.1.0/HD2-IAS_2.1.0_Offline_Update.zip)

新增可选的手动第一人称。在首页点击「生成第一人称组件」，把生成的 ZIP 和新版 IAS 引导包一起导入管理器，启用并部署。默认按 F9 切换视角，可在 F4 面板的「快捷键」页改键。不装组件也能正常使用幻化。请勿同时启用其他第一人称 Mod。

大部分 IAS 二次元角色在制作时会把脖子保留在身体模型上。我们专门为这类模型微调了第一人称镜头的位置和低头角度。使用绝大部分模型时，低头就能直接看到欧派，脖子也不会挡住视野。

修复普通旧 Mod 幻化后，原生开镜时手腕与手指跟随不同动作导致的双手错位。改进相连布条的物理碰撞。

更新后请重新生成并替换 IAS 引导包，部署后重启游戏。已转换的旧 Mod 无需重新转换。

2.1.0 是新的更新中转版本。2.0.5 至 2.0.9 可直接更新。2.0.4 及更早版本请下载 2.1.0 安装包，也可先升级至 2.0.5 再更新。下一个中转版本将不再直接支持 2.0.5 及更早版本。

## 2.0.9 历史版本

[2.0.9 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.9/HD2-IAS_2.0.9_Setup_x64.exe) · [2.0.9 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.9/HD2-IAS_2.0.9_Offline_Update.zip)

修复 2.0.8 转换部分旧护甲时误报“无有效骨骼权重”或“不支持的顶点字段”的问题。转换器会保留可直接使用的原始模型数据，识别旧包中重复记录的相同部件。

部分模型无法生成军械库预览或读取封面时，仍可导出完整的 F4 幻化。受影响的部位在军械库显示实际装备，详情见转换日志。

修复输出目录里其他 ZIP 被占用时整批转换中断的问题。同一 Mod 的不同版本可使用不同文件名批量导出。若管理器标识相同，请只安装其中一份。

此前转换失败的模型请用原包重试。已正常使用的模型无需重转，也无需更换引导包。

<details>
<summary>历史版本与下载</summary>

## 2.0.8 历史版本

[2.0.8 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.8/HD2-IAS_2.0.8_Setup_x64.exe) · [2.0.8 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.8/HD2-IAS_2.0.8_Offline_Update.zip)

修复 2.0.7 对部分旧 Mod 的蒙皮数据判断过严，导致原本能转换的模型报「不支持的顶点字段」或「无有效骨骼权重」的问题。此前转换失败的模型请用原包重试，已正常使用的模型无需重转。

改进多组件包转换。同一归档下可叠加的组件重号时，转换器会按顺序重新编号，主文件和配套文件一起处理。不同配色、分辨率等互斥版本仍需分开选择。

改善部分 IAS 角色在第三人称跑动时右手偏离握把的问题。请重新导出与你的环境匹配的引导包，在 Mod 管理器中替换旧引导包并重新部署。

<details>
<summary>历史版本与下载</summary>

## 2.0.7 历史版本

[2.0.7 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.7/HD2-IAS_2.0.7_Setup_x64.exe) · [2.0.7 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.7/HD2-IAS_2.0.7_Offline_Update.zip)

部分非 IAS 旧护甲的顶点权重总和有细微偏差，角色移动越远，模型越容易拉伸或开裂。转换器现在会校正这类偏差，保留原有的骨骼绑定和晃动效果。受影响的旧护甲请用原包重新转换，在 Mod 管理器里替换旧成品。

改进了普通旧护甲的附加骨跟随，减少切换外观后原甲部件露出的情况。修正了部分带校准的 IAS 角色跑动时手部与装备错位的问题。

F4 面板可以拖动标题栏调整位置，右下角的减号和加号可调整大小。位置和大小会自动保存，点击「复位」可恢复默认布局。面板显示不全或没有出现时，可以试试关闭游戏里的「动态分辨率缩放」。

请重新导出与你的环境匹配的引导包，在 Mod 管理器里替换旧引导包并重新部署。

面板皮肤支持 MP4 静音循环背景。把视频命名为 background.mp4，放在 skin.json 旁边。皮肤制作教程和 AI 制作技能已同步更新。

<details>
<summary>历史版本与下载</summary>

## 2.0.6 历史版本

[2.0.6 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.6/HD2-IAS_2.0.6_Setup_x64.exe) · [2.0.6 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.6/HD2-IAS_2.0.6_Offline_Update.zip)

《绝地潜兵 2》更新了装备登记文件。IAS 2.0.5 遇到新文件时误用了旧版装备参考，导致部分旧护甲和带骨骼包的 IAS Mod 转换失败。2.0.6 改为直接核对游戏里实际使用的护甲资源。

遇到资源不符、材质读取失败或骨骼包有问题时，转换器会显示具体原因，停止该项并清理临时文件。军械库预览也会直接报告网格或资源错误。

之前转换失败的 Mod，请更新客户端后用原包重新转换。已转换成功的 Mod 可以继续使用。

<details>
<summary>历史版本与下载</summary>

## 2.0.5 历史版本

[2.0.5 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.5/HD2-IAS_2.0.5_Setup_x64.exe) · [2.0.5 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.5/HD2-IAS_2.0.5_Offline_Update.zip)

1. 修复 LAS-22「切变」及其他枪械在跑步、冲刺时可能出现的右手脱离握把或手腕歪斜。
2. 补齐现版游戏中五种枪械模型的识别。武器切换时重新确认当前握持的枪，减少连续跑动时的重复查询。

更新后请重新生成当前使用的 IAS 引导包，在 Mod 管理器中替换并部署，再重启游戏。现有角色 Mod 可以直接使用。

<details>
<summary>历史版本与下载</summary>

## 2.0.4 历史版本

[2.0.4 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.4/HD2-IAS_2.0.4_Setup_x64.exe) · [2.0.4 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.4/HD2-IAS_2.0.4_Offline_Update.zip)

1. 修复从舰桥进入任务后，F4 幻化偶尔退回实际装备并提示 AVATAR 的问题。
2. 适配了用了晃动权重非IAS老mod的转换。
3. 2.0.4 成为 2.0 系列在线更新的中转版本。旧版先更新到 2.0.4，重启客户端后即可检查后续更新。

更新后请重新生成 IAS 引导包，在 Mod 管理器里替换并部署。需要补回挂件晃动的非 IAS 老 Mod，请用原包重新转换。

<details>
<summary>历史版本与下载</summary>

## 2.0.3 历史版本

[2.0.3 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.3/HD2-IAS_2.0.3_Setup_x64.exe) · [2.0.3 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.3/HD2-IAS_2.0.3_Offline_Update.zip)

1. 修复同一角色在游戏场景和预览场景中更新时步态修正中断的问题，补上起跑和刚进入冲刺时的动作识别。
2. 适配新版武器挂点，补齐投掷、持盾和搬运时的握持动作。
3. 同步 AQ SDK 2.9.0，新增 PS-26、PS-01 的身体和头盔识别。
4. 转换旧模型时，按部件匹配新旧骨架。即使骨骼没有名称或名称重复，也会保留原来的骨骼顺序。
5. 补齐部分 Basic+ 模型在 F4 手选外观时缺失的材质和贴图，针对「随装备」正常、手选后全身变紫的情况。
6. 「不用 MDL」的 IAS 自有前置现在可以启动新版客户端生成的 DLSS5 专用包，无需另装 MDL3。

更新后请重新生成 IAS 引导包，在 Mod 管理器中替换并部署。遇到上述骨架或材质问题的模型，请用原包重新转换，有配套骨骼包的一起选。使用自有前置启动 DLSS5 时，还需重新生成并部署 DLSS5 专用启动包。

<details>
<summary>历史版本与下载</summary>

## 2.0.2 历史版本

**2.0.2 信标握持补丁**　修复第三人称举起、握住和投出战略配备信标时的右手错位。更新后，请重新生成与当前用法对应的 IAS 引导包，在 Mod 管理器替换、启用并部署，随后重启游戏。现有模型可直接继续使用。

[2.0.2 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.2/HD2-IAS_2.0.2_Setup_x64.exe) · [2.0.2 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.2/HD2-IAS_2.0.2_Offline_Update.zip)

## 本次更新

- 旧 Mod 把完整的 4K 和 8K 版本放在同一个压缩包时，转换前可选择其中一种，保留该版本的护甲、材质和贴图。
- 普通旧护甲支持按 Patch 编号叠加材质绑定补丁。遇到同一部件含有无法判断如何合并的模型差异，转换器会提示选择所需版本。
- 修复部分普通旧护甲跨甲后跑步姿态异常、左右手臂不随动作的问题。遇到这类问题，请用原始模型重新转换并替换管理器里的成品。
- 修复部分头盔引用身体包中的材质和贴图时进游戏变成亮紫色的问题。请用原包重新转换。
- 首页新增安装步骤和视频教程。更新后的 IAS 自有前置能识别 DLSS5 专用启动包，并在启动日志中提示。启用现有 DLSS5 启动包仍需 MDL3，客户端安装检查会给出切换步骤。

## 安装与升级

新安装或从 1.6 升级请运行 EXE。2.0.0 和 2.0.1 可在线更新，也可在「检查与更新」导入离线 ZIP。已正常工作的模型可继续使用；出现手臂错位、异常跑姿或本次涉及的紫色材质问题的模型，请从原始包重新转换并替换。想看到新的识别提示，请重新导出并部署引导包。现有 DLSS5 启动包仍需 MDL3 才能启用。

## 2.0.1 历史版本

[2.0.1 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.1/HD2-IAS_2.0.1_Setup_x64.exe) · [2.0.1 离线更新包（ZIP）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.1/HD2-IAS_2.0.1_Offline_Update.zip)

## 本次更新

- 旧 Mod 转换现在区分同槽的黑白材质等互斥选项，选择一种配色时保留共同主体。修复部分旧 IAS 骨骼包配对失败，支持 SDK 导出的单套骨骼包。
- 修复部分旧 IAS 模型保存了过时的手脚局部姿态而无法转换的问题。转换时用模型和骨骼包的父子骨骼绑定矩阵核对后还原。
- 适配使用旧版 Basic+（OLD_SEAF）默认模板的模型，转换时保留原贴图和现有模板支持的材质参数，并补齐父材质加载依赖。
- 头盔或身体的军械库预览装不下全部外观时，转换器继续生成舰桥和任务可用的幻化。受影响的军械库选项显示实际装备。
- 面板默认用 F4 打开。点击面板顶部的「快捷键」可从 F1 至 F12 选择新按键，立即生效并保存。升级后请重新生成当前使用的引导包，在 Mod 管理器中替换、部署后重启游戏。

## 安装与升级

全新安装或从 1.6 系列升级，请运行安装程序。已安装 IAS 2.0.0 的玩家，可在「检查与更新」在线更新，或直接导入本页的离线 ZIP。更新后请重新生成引导包，在 Mod 管理器中替换并部署，再重启游戏。之前因上述问题转换失败或材质异常的模型，请用原始包重新转换。

## 2.0.0 历史版本

**更新通知 · 游戏骨架适配**　请在客户端「检查与更新」安装本次更新，重新生成引导包，并用原始素材重新转换所有用于 IAS 幻化的 Mod。在管理器中替换旧包、启用并部署，再重启游戏。

安装包发布在 [Releases](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases)

[2.0.0 安装包（EXE）](https://github.com/Estecsky/HD2-Integrated-Armor-System/releases/download/V2.0.0/HD2-IAS_2.0.0_Setup_x64.exe)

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

</details>

</details>

</details>

</details>

</details>

</details>

</details>

</details>
