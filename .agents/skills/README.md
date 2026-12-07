# 技能目录规范

本目录存放「大杨的小龙虾」的项目级技能。

## 结构

```
.agents/skills/
├── <skill-name>/
│   ├── SKILL.md          # 主入口（必须）
│   ├── scripts/          # 可选：脚本
│   └── references/       # 可选：参考资料/模板
└── README.md             # 本文件
```

## 发现与使用流程

1. 接到任务后，先检查 `.agents/skills/` 中是否已有可复用技能
2. 本地没有合适技能，再到 GitHub 开源仓库和 Skills.sh 搜索
3. 优先选择来源清晰、结构规范、说明完整、风险较低的技能
4. 安装到 `.agents/skills/<skill-name>/`
5. 安装后更新 AGENTS.md 或本说明，使后续对话能直接复用
6. 找不到合适技能时，自行完成任务，但优先沉淀成可复用技能
7. 避免重复安装相同技能，保持目录整洁

## 建议优先级（全能日常助手）

- **内容生产**：dayang-qu-ai、humanizer-zh-pro、briefing-generator、article-writer
- **技术开发**：ui-ux-pro-max、seo-audit、ai-image-generation
- **自动化**：github-actions-scheduler、issue-automation
