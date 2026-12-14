# 组织上下文目录

由 Grape 自动维护，按 L0/L1/L2/L3 分层：

- `rules.md`：L0 组织硬规则（最高优先级，不可被仓库规则覆盖）
- `profile.md` / `architecture.md`：L1 组织简介与架构原则
- `standards/`：L1 组织规范
- `repos/<provider>/<owner>/<repo>/context.md`：L2 仓库目录条目与摘要；完整 project-info/知识仍在目标仓库
- `knowledge/`：组织知识（active）
- `demands/<需求号>/`：L3 需求 brief、下派计划、验收结论
- `index.json`：机器可读索引（路径/大小/哈希）

> 执行日志、完整对话、构建产物不写入本目录；详细内容留在子仓/平台存储。
