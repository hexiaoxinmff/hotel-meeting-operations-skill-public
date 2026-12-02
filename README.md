# HM-002 V0.3.0｜酒店会务运营 Skill

这是同事安装包与验收材料的 Git 仓库。安装目录是 `hotel-meeting-operations/`；操作说明在 `使用指南.md`；TC02 补充验收归档位于 `验收材料/桌面版集成验收/`。

## 交付边界

本次 V0.3.0 是 V0.3 MVP 的正式交付包整理，不改动 Skill 核心能力，不代表真实酒店生产验收。当前证据来自 Codex 桌面版和模拟数据。所有 Agent 输出必须经过人工审核；真实容量、排期、库存、价格、合同、人员、安全和批准以酒店授权来源为准。

V0.2.1 FIX-003 曾未通过，FIX-004 整体尚未验证；本版本没有把它们标记为通过。

## 下载与安装

从本公开仓库的 **Releases → V0.3.0** 下载 `HM-002-V0.3.0-hotel-meeting-operations-skill.zip`。核对 `SHA256SUMS_V0.3.0.txt`，解压后按 `使用指南.md` 安装。

建议 Codex 用户级安装到 `%USERPROFILE%\.agents\skills\hotel-meeting-operations\`；项目级安装到 `<项目>\.agents\skills\hotel-meeting-operations\`。若同名目录已存在，不要覆盖。

## 目录

- `hotel-meeting-operations/`：可安装 Skill。
- `使用指南.md`：安装、调用与人工审核流程。
- `验收材料/桌面版集成验收/`：TC01/TC02/TC03 桌面原始记录、TC02 补充材料及 Agent 来源核查。
- `dist/`：可下载的干净安装 ZIP。
- `SHA256SUMS_V0.3.0.txt`：仓库交付文件的 SHA-256 清单（清单自身除外）。