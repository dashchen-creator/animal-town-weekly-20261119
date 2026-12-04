> 公网阅读副本。已有公开附件保留链接，工程内原件在对应项目档案查看。
> 原文 SHA-256 28d62cf288632e3629546162e3f7b1cbfa071c8ead01cf0164b5ff4eba5b6781

# 工程 Agent、Skill、工具与原型核验

| 工作面 | 使用的现有工程 Agent / Skill | 工具及本轮用途 |
| --- | --- | --- |
| 场景与施工 | `animal_food_city_scene_design`、`animaltown-scene-art`、`mego-world-map-art`、`game-map-art-production` | 原档 `scene-player.js` 和 `spine-viewer.js` 用于定位图层和动作。FFprobe 实测六段施工／换店媒体。工程后续的作者工具包括 GIMP 3 原生装配、Spine 与 Godot，出图和回装状态按各批记账。 |
| 棋盘、订单、加工与 UI/UE | `animal_food_city_ui_ue`、`game-feedback-loop`、`ui-interaction-delivery` | FFprobe 验证六段重点 Android 录像有音轨，Godot 控制台确认 4.7.2，按实际宿主定位 FairyGUI 作者源、发布脚本和业务场景入口。 |
| 人工审核 | 延用 r587 已交付索引、Board Series/Next 链和角色、菜单目录 | 既有浏览器审核页加本机持久化。Python 回环服务管理意见，Playwright 在 Edge 验证浏览和提交。 |

## 场景和施工样例

| 原型 | 初始／施工机位 X、Y、显示尺度 | 证据覆盖 |
| --- | --- | --- |
| 10010 街正面墙体、窗板与门柱 | [13.44, -12.25, 9.20]／[13.44, -12.25, 11.20] | 槽 10101，Unity 动作约 6.667 秒，施工前／中／后原记录 17／44／26 层。有同机位前后帧、原曲线回放和 Godot 对照操作窗口录像。 |
| 20010 双层肉食陈列木柜 | [29.71, -19.55, 9.20]／[29.71, -19.55, 15.85] | 槽 20101，动作 3.8 秒，原记录 3／3／0 层，三套 Spine 原型。完工表现查现有回放。 |
| 30010 原档第 1 项建设 | [20.32, -21.15, 9.20]／[20.32, -21.15, 13.00] | 槽 30101，动作约 4.867 秒。原记录 2／4／1 层，Godot 对照 2／0／1，角色动作与施工绑定声音待补。 |

84 项施工的历史证据中，首店 10 项有 Godot 对照实际窗口，二三店 74 项的逐项施工依据为资产回放。三个样板原曲线媒体无音轨，施工绑定音效另记。第三店第 3–15 波连续原端、完工和奖励关闭／恢复待取证。

## UI、棋盘和菜单

| 原型 | 原端证据 |
| --- | --- |
| 首合和菜篮 `ux-01-first-generator` | `00_full.mkv` 1532.5–1542.5 秒。棋盘原状态与反馈组件分别查 `page-03`、`page-04`。 |
| 首单 10001／番茄 200002 | `00_full.mkv` 2315.378–2327.378 秒，`page-05`。 |
| 加工的装料、启动、收取 | `06_gameplay.mkv` 4697.727–4707.727、5010.927–5027.927、5075.862–5085.862 秒，`page-07`。 |
| 星箱 | `11_resume.mkv` 2247.415–2260.415 秒，`page-12`。 |

生菜丝 500001 基础 10 秒、订单 10503。胡萝卜条 500004 基础 80 秒、订单 10703。原端设备等级或加成可影响实际显示时间。面板截图通过 `menu-ui-detail`、`menu-ui-device` 回查。免费加速点击后的反馈待补。

Godot 原版对照的实际入口为 `FoodStar/FoodStar/project.godot`。FairyGUI 使用 `source/FGUIEditor/FGUIProject.fairy` 与 FGUIUIService。正式 AnimalTownClient 的作者发布路径为自己工程的 `source/Tools/FGUIPublish/publish_fgui.ps1`，当前入口已按 StageOnly 检查。素材和工具入口均以只读定位和证据审核使用。
