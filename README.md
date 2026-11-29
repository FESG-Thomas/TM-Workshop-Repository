# 个人工作台 L0（MY WORKSHOP）

单文件 HTML 工作台（原生 JS，无外部依赖）：「我的任务」板块 + AI 接手指令生成器 + Agent 启动器（本地客户端优先唤起 / 网页回退双通道）。

- **所有者**：缪晓阳（Thomas）
- **数据真相源**：钉钉多维表「个人工作台 · 唯一真相源」 https://alidocs.dingtalk.com/i/nodes/AR4GpnMqJzMvR7gltbbj6p2gVKe0xjE3
- **访问地址**：GitHub Pages（开启后回填，形如 https://<username>.github.io/personal-workbench/）

## 当前项目（5 个）

蝶梦家书 / 商米中国区 2027 SP·BP / 渠道 4.0 变革 / 工作台和知识库 / 会议和待办（新增，数据待填）。

## 更新流程（任何 AI 均可执行）

1. `git clone` 本仓库；
2. 修改 `index.html` 中的 `DATA_ISLAND`（任务 / 决策 / 项目）或界面逻辑；
3. **数据变更必须同步多维表**（本页为镜像快照，与多维表冲突时以多维表为准）；
4. `git commit && git push`——GitHub Pages 自动部署，地址不变；
5. 在多维表 doc_index 表 doc-wb-03 记录更新版本说明。

## 数据契约要点

- `task_id` / `decision_id` **全局唯一**（2026-11-29 曾发生 t-wb-14/15 撞号，已改号 t-wb-16/17 修复；新增任务前先查最大编号）；
- 任务字段：task_id / title / description / group / status(todo|in_progress|done|cancelled) / priority(P0-P3) / due_at / project_id / source_platform / updated_at；
- 决策只追加不改写；source_platform 记录实际维护端（doubao / qianwen / workbuddy / manual）。

## 版本

V7（2026-11-29）：新增「会议和待办」项目；仓库化，迁移 GitHub Pages 独立地址。
