# LLM-Wiki知识库搭建

> 用 Raw、Wiki、Schema 三层结构和五步流程，把零散资料持续整理成可查询、可关联、可增量更新的个人知识库。

## 正文

### 三层结构

- **Raw**：原始文章、论文、笔记、本地文件等，AI 只读不改，是事实来源。
- **Wiki**：AI 整理后的来源摘要、概念页和实体页，持续维护。
- **Schema**：AGENTS.md 等规则，规定目录、命名、来源标注、冲突处理、查询和收尾动作。

### 五步流程

1. 搭骨架：建立 raw、wiki/concepts、wiki/entities、wiki/sources、index.md、log.md 和 AGENTS.md。
2. 存资料：网页可用 Web Clipper 采集，本地文件可直接放入 raw；资料质量决定知识质量。
3. 整理：先建来源页，再补概念和实体，最后检查双链；只处理新增或变化资料。
4. 使用：先查 index.md，再读相关知识页；信息不足时回溯 raw，并在回答末尾注明依据。
5. 定时更新：每日检查新增/变化资料，定期检查失效链接、孤立页面和冲突结论。

### 本库的适配

根据用户确认，Documents 中的资料摘要不写入只读的 raw，而是按原相对路径写入 wiki/sources；raw 仅保存既有网页剪藏等原始资料。

## 来源
- [[wiki/sources/web/手把手教你用WorkBuddy+Obsidian搭建一个会自我进化的个人知识库.md|手把手教你用WorkBuddy+Obsidian搭建一个会自我进化的个人知识库.md]]

## 相关页面
- [[WorkBuddy]]
- [[Obsidian]]

## 更新时间
2026-12-11 22:12:39
