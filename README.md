# event-transcript-curation

面向活动运营与内容团队的**活动文字稿转写清洗、重点高亮汇编与小红书金句/QA 卡片提炼** Skill。

## 核心能力

1. **ASR 原始转写稿清洗**：去除口癖与无关杂音、还原 `Speaker 1 / 2` 真实姓名、修正专有名词与同音错别字，同时严格保留嘉宾原汁原味的口语表达。
2. **单份完整 `.docx` 汇编与文档内黄色高亮**：按「主题分享 / 圆桌对谈 / 现场 Q&A」分层整理（可选对齐嵌入原 PPT 截图），并用 Word 原生黄色高亮（`WD_COLOR_INDEX.YELLOW`）直接标出新颖、反常识观点与高信号问答。
3. **小红书图文卡片提炼（可选）**：区分「Q&A 卡片」与「非 Q&A 观点卡片（观点提炼 + 对照原文）」，自动将问题改写为非第二人称、拆分多合一问题，并将每张卡片原话精简至约 150–200 字。

## 文件说明

- `SKILL.md`：Skill 核心指令文件，可直接导入支持 Agent Skills 的 AI 工具（如 Codex、Gemini、Claude 等）。
- `DEPLOYMENT-AND-USAGE.md`：面向团队同事的部署与使用说明（含安装提示词、标准操作流程与防踩坑指南）。

## 快速开始

请直接查看 [`DEPLOYMENT-AND-USAGE.md`](./DEPLOYMENT-AND-USAGE.md)。
