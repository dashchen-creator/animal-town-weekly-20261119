> 公网阅读副本。已有公开附件保留链接，工程内原件在对应项目档案查看。
> 原文 SHA-256 c921599fd888016321df6d6403840514b29ad299c1a5204992a128d690386be1

# RR AppsFlyer / Firebase 广告事件接入归纳

整理时间：2026-12-04
整理范围：RR 的 AppsFlyer（AF）事件实现，供动物镇客户端后续移植参考。

## 0. 先说明代码位置

- RRClient（Godot 工程）里**没有** AppsFlyer / Peapod 事件代码；只有 `MegoProto/proto/game/player/advertising_tracking.proto` 的 `AdvertisingDomain` / `AdvertisingLedger` / `AdvertisingDelivery` 定义，C++ 服务端目前未引用。
- 实际 AF 实现在 RR 的 Unity 行为基线：`（公司工程路径）`。

关键文件：

| 文件 | 作用 |
| --- | --- |
| `Assets/Scripts/Game/Model/DataTracking/AdvertisingEventCatalog.cs` | **49 条自定义事件的唯一名称/频次来源** |
| `Assets/Scripts/Game/Model/DataTracking/AdvertisingEventModels.cs` | 目标（AF/Firebase）、频次枚举、投递模型 |
| `Assets/Scripts/Game/Model/DataTracking/AdvertisingEventRules.cs` | 体力购买分档规则 |
| `Assets/Scripts/Game/LocalServer/LocalAdvertisingLedger.cs` | 购买/体力/标准事件事实 |
| `Assets/Scripts/Game/LocalServer/LocalAdvertisingLedger.Business.cs` | 业务成功事实 → 广告事件的映射 |
| `Assets/Scripts/Game/SDK/SDKManager.Advertising.cs` | 待发事件投递、SDK 发送、服务端交接确认 |
| `Assets/Scripts/Game/SDK/GpcSdkStartupClient.cs` | Peapod / Firebase / AF 初始化与挂载 |
| `Assets/Scripts/Game/SDK/SdkRuntimeConfiguration.cs` | AF Dev Key、包名、Firebase 项目等配置 |

## 1. 总体机制

1. 只有 `USE_SDK` 编译符号的包才采集广告事实。
2. 业务操作成功时，在**同一次本地存档提交**里写入广告账本 `AdvertisingLedger`（累计、里程碑位、待发 `pending_deliveries`），不是单独打点。
3. `SDKManager` 在登录就绪或业务事件提交后触发投递；**每帧最多处理一条**待发记录，依次发 Firebase、AppsFlyer。
4. SDK 接收成功后调用服务端 `AcknowledgeAdvertising` 记录 `handed_off_targets`；两端都确认后才删除待发项。确认失败只补记账，不重复发 SDK。
5. 所有自定义事件名、目标、频次集中在 `AdvertisingEventCatalog`，玩法代码不得直接拼写线上事件名。

## 2. 自定义事件（AF + Firebase 双发，共 49 条）

`AdvertisingEventCatalog.CustomEventTargets = AppsFlyer | Firebase`，AF 与 Firebase 使用**同名事件**。以下“频次”是去重口径。

### 2.1 付费

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `purchase_first` | 首个已核销（redeemed）的支付订单 | 账号一次 |
| `rechargetimes_2` | 第 2 个已核销支付订单 | 账号一次 |
| `recharge_0_99` | 订单金额 ≥ 0.99 USD | 每订单 |
| `recharge_1_99` | 订单金额 ≥ 1.99 USD | 每订单 |
| `recharge_2_99` | 订单金额 ≥ 2.99 USD | 每订单 |
| `recharge_3_99` | 订单金额 ≥ 3.99 USD | 每订单 |
| `recharge_4_99` | 订单金额 ≥ 4.99 USD | 每订单 |
| `recharge_9_99` | 订单金额 ≥ 9.99 USD | 每订单 |
| `recharge_14_99` | 订单金额 ≥ 14.99 USD | 每订单 |

### 2.2 体力购买

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `buy_energy_free` | 首次免费体力领取（0 钻） | 每次成功 |
| `buy_energy_1` | 10 钻购买体力 | 每次成功 |
| `buy_energy_2` | 20 钻购买体力 | 每次成功 |
| `buy_energy_3` | 40 钻购买体力 | 每次成功 |

其他价格不硬塞档位，不产生 AF 自定义事件，只保留业务明细。

### 2.3 棋盘、订单、任务

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `open_board` | 首次进入主棋盘 | 账号一次 |
| `order_submitted` | 每次订单成功交付 | 每次成功 |
| `task_completed` | 每个可见任务领奖 | 每次成功 |
| `twenty_merges_completed` | 主棋盘累计 20 次合并 | 账号一次 |

### 2.4 服装、换装

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `clothing_obtained` | 每开一个时装盲盒 | 每次成功 |
| `clothing_obtained_20` | 累计开 20 个时装盲盒 | 账号一次 |
| `clothing_obtained_50` | 累计开 50 个时装盲盒 | 账号一次 |
| `makeover_save` | 保存一次换装（部位选择变化） | 每次成功 |
| `d1_clothing_obtained_5` | 首日累计开 5 个盲盒 | 首日一次 |
| `d1_makeover_save_3` | 首日累计保存 3 次换装 | 首日一次 |
| `d1_makeover_save_10` | 首日累计保存 10 次换装 | 首日一次 |

### 2.5 等级

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `player_lv_5` | 等级跨过 5 | 账号一次 |
| `player_lv_10` | 等级跨过 10 | 账号一次 |
| `player_lv_15` | 等级跨过 15 | 账号一次 |
| `player_lv_18` | 等级跨过 18 | 账号一次 |
| `player_lv_20` | 等级跨过 20 | 账号一次 |

### 2.6 章节

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `chapter_complete_1` | 区域 1 全部可见任务完成 | 账号一次 |
| `chapter_complete_2` | 区域 2 全部可见任务完成 | 账号一次 |
| `chapter_complete_3` | 区域 3 全部可见任务完成 | 账号一次 |
| `chapter_complete_4` | 区域 4 全部可见任务完成 | 账号一次 |
| `chapter_complete_5` | 区域 5 全部可见任务完成 | 账号一次 |
| `chapter_complete_7` | 区域 7 全部可见任务完成 | 账号一次 |

### 2.7 星级订单

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `star_order_1` | 星级订单累计领奖轮次跨过 1 | 账号一次 |
| `star_order_3` | 星级订单累计领奖轮次跨过 3 | 账号一次 |

### 2.8 七日任务、每日挑战、Boss

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `d1_seven_day_task_2` | 首日完成 2 个七日任务 | 首日一次 |
| `complete_task_7days` | 七日任务大奖领取 | 账号一次 |
| `d1_dailychallenge_step1` | 首日完成每日挑战第 0 轮 | 首日一次 |
| `d1_dailychallenge_step2` | 首日完成每日挑战第 1 轮 | 首日一次 |
| `d1_boss_step_1` | 首日订单 Boss 首次进入阶段 1 | 首日一次 |

### 2.9 活动

| 事件名 | 触发时机 | 频次 |
| --- | --- | --- |
| `d1_events_step1_101` | 首日完成饼干工坊第 0 轮 | 首日一次 |
| `events_complete_101` | 饼干工坊活动完成 | 账号一次 |
| `d1_events_step1_102` | 首日完成 2 个积分奖励阶段 | 首日一次 |
| `events_complete_102` | 积分奖励活动完成 | 账号一次 |
| `events_complete_103` | 转盘活动完成 | 账号一次 |
| `events_complete_subboard` | 子棋盘图鉴全组奖励领取（含到期补发） | 账号一次 |
| `d1_sub_board_merge_20` | 首日副棋盘累计 20 次合并 | 首日一次 |

## 3. 标准事件（仅 Firebase）

这两个使用 Peapod 标准事件编码，**只发 Firebase，不发 AF**。

| 事件名 | 触发时机 | 参数 |
| --- | --- | --- |
| `earn_virtual_currency` | 付费订单的付费货币到账 | `pcid`（支付订单 PCID） |
| `spend_virtual_currency` | 钻石买体力、或虚拟道具购买 | `item_id`、`value`（数量/钻石数） |

## 4. 其他 Firebase 事件（非 AF）

`SDKManager.cs` 另有 Firebase 自定义事件，用于产品健康度/市调，不属于 AF 目录：

- `NetworkClosed`、`ConnectSuccess`、`ReconnectSuccess`、`ReconnectFailed`
- 市调包 `GAME_START`（附设备内存等参数）

## 5. 参数与标准 AF 事件的差异

- 49 条自定义事件投递 AF 时参数为**空字典**：`TrySendAppsFlyerEvent(_delivery.EventName, EmptyAdvertisingParameters)`。
- 未使用 AF 官方 `af_purchase` / `af_level_achieved`；`purchase_first`、`recharge_*` 等只是事件名，没有 `revenue`、`currency`、`content_id`。
- 设计文档《广告事件接入分析与计划 2.0》提到的 `af_purchase`（带 revenue/currency/content_id）与当前实现不一致；以代码实现为准，移植前需和 RR 广告负责确认是否要补参数。
- 没有找到客户端上报 AppsFlyer ID / 安装归因来源（media_source、af_status）到登录或玩家画像的代码；设计文档有此要求，当前实现未见。
- 没有找到 OneLink / 深链 / UDL 处理代码。

## 6. 初始化与配置

- 配置来源：`Resources/GPCSDK/rr_sdk_runtime_config.json`
  - `AppsflyerDevKey`（为空则不启用 AF，只打 warning）
  - `AppleAppId`
  - `AndroidPackageName`
  - `FirebaseProjectId`
- `GpcSdkStartupClient.InitializePeapod()`：
  - Editor/Android/iOS 挂 `GPCADVendorFirebase`
  - 非 Editor 的 Android/iOS 且 Dev Key 非空时挂 `GPCADVendorAppsflyer`
  - 根据 Debug 包设置 Peapod / AF 调试日志
  - `PeapodSDK.GeneralEventSender.Initialize(GameId)`
  - GDPR/同意状态在 V2 协议回调后设置，不在初始化时伪造
- 事件发送前要求已登录且目标 vendor 已挂载；未挂载时保留待发项，不告警。

## 7. 移植到动物镇的注意点

1. 动物镇目前没有 AF 事件实现；Peapod AF 插件在 `client/project.godot` 中启用，但没有任何游戏代码调用 `PeapodSDK` / `SendEvent`。
2. 若沿用 RR 方案，需要：
   - 把 49 条名称/频次目录落到动物镇的配置或常量层
   - 在业务成功事务里记待发事实，避免单独打点丢事件
   - 实现“发 SDK → 记 handed_off → 两端确认后删除”的交接流程
   - 先确认 AF 自定义事件是否需要 revenue 参数，以及 AF ID/归因上报是否要做
3. 动物镇的 Peapod AF vendor 版本是 7.0.4，RR Unity 侧也是 GPC/Peapod 体系，但 RR 的深链/UL 也未实现；不要直接照搬 Kotlin 文档。
