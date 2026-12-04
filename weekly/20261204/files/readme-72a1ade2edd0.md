> 公网阅读副本。已有公开附件保留链接，工程内原件在对应项目档案查看。
> 原文 SHA-256 d7af01395fb83064dbf3d0a082dc21155ac4c3a51432c61b8ab9479522d7af8d

# AnimalTownClient SVN 更新与旧客户端归档

已按用户确认完成：完整归档旧 client，接受远端删除，撤销旧目录因树冲突产生的复制添加状态，并再次更新整个 AnimalTownClient。未提交 SVN。

## 最终核验

- 核验时远端最新版本：r698。
- 整个工程的 40741 个有效 SVN 节点统一更新到 r698；不存在稀疏检出遗漏。
- 未解决的文本、属性和树冲突：0。
- 旧 `client` 原路径已不存在，旧路径 SVN 节点数为 0，复制添加状态已撤销。
- 没有未完成的 SVN 工作队列或工作副本锁。
- 5 份现有未提交文件修改保持原样；7 个未入库资料入口保留在原位置。本轮没有提交仓库。

## 完整旧端归档

归档目录：`old-client-r677/`。

旧端的 **11,406 个文件、842,496,273 字节** 已完整移动到该目录，包含源码、资源、原有本地修改、未入库文件和 `.godot` 缓存。移动前后全部文件的集合和 SHA-256 一致，没有丢失或替换文件。

旧端本地独有内容同时有独立 ZIP 备份：

- `AGENTS.md` 的本地修改。
- `features/merge_board/flambe_order_guidance.gd`。
- `tests/test_flambe_early_guidance_window.gd`。
- `LocalOnly/background_capture_20261116/`：2 个文件。
- `LocalOnly/ua_a_gameplay_20261117/`：3 个文件。

归档用于回查和回退，不是当前正式运行目录；本轮没有把旧端逻辑直接移植到结构不同的新端。

## 修改与未入库资料备份

- `local-progress-before-update.zip`：2,948 份本地修改、未入库文件和启动入口上下文，另含修改文件对应的 SVN 基线、冲突记录与指纹清单。
- ZIP 大小：2,566,200,793 字节。
- SHA-256：`ae3d5900b93b93120c88d31c5d2dd9dfefabf9023810f288c0f45e7cc194bd09`。
- 备份通过解包与逐文件指纹验证。完整更新及旧端归档之后，2,948 份原始文件全部核对一致；旧端的 8 份独有文件按新归档位置核对。
- 原有设计、动画和 UA 未入库资料仍在原位置；没有改动以前任务的备份。

仍保留的 5 份未提交修改：

- `.agents/skills/SKILL_INDEX.md`。
- `.agents/skills/art/animaltown-character-spine/SKILL.md`。
- `.agents/skills/art/animaltown-character-spine/agents/openai.yaml`。
- `.agents/skills/ui/merge2-ux-design/SKILL.md`。
- `docs/ai_corrections.md`。

## 冲突来源与处理依据

- 远端 r696 删除旧 `client`，提交说明为 `Remove legacy AnimalTown client from SVN`。
- 新端在 r693 独立加入，r694 从 `client_foodstar` 改名为 `client_tailwood`，并非旧 `client` 的直接改名。
- 用户明确选择完整归档旧端、保留本地资料并接受远端删除。
- 先完整移动归档并校验，再通过 SVN 客户端 API 清除树冲突、只撤销旧复制添加元数据；没有直接写 SVN 数据库。

## 当前启动入口提示

新客户端入口为工程根下的 `client_tailwood/Play.cmd` 或 `client_tailwood/project.godot`。根目录原有 `workspace.json`、`Start-Game.cmd`、`Start-Editor.cmd` 和部分工程说明仍引用退役的 `client`，这是远端目录调整后留下的已有不一致。本轮保持这些文件原样，没有自动改动运行入口，也未进行游戏运行验收。

## 核验证据

- `archive-preconditions.json`：移动前核验及用户确认。
- `old-client-manifest.json`：旧端完整文件指纹。
- `archive-and-resolution-proof.json`：完整归档与冲突解除结果。
- `backup-manifest.json`、`local-progress-before-update.sha256`：本地修改与未入库资料备份。
- `status-before.json`、`status-before-archive.json`、`status-after-update.json`、`final-svn-status.json`：各阶段 SVN 状态。
- `preservation-after-update.json`：第一轮更新后的资料核验。
- `final-update-verification.json`：最终远端版本、全工程版本一致性、本地修改与资料保留结果。
- `pending-client-AGENTS.patch`：原本地说明差异，现已随旧端完整归档保留。

一次性 SVN 更新脚本已在处理完成后移除；原始备份、回退目录和上述验证证据继续保留。
