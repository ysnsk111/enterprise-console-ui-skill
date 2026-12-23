# enterprise-console-ui-skill

[English](README.md) | 简体中文

一个 AI 智能体技能（skill），用于设计、重构和评审控制台、管理后台、运营后台、团队工作区、仪表盘以及 SaaS 设置页。

它以 Google Cloud、Oracle、AWS 等云厂商控制台为参照，追求严谨、清晰、易于扫读的结构，而不是拼凑一堆卡片。它不适用于落地页或营销页，可与 [ui-aesthetics](https://github.com/ysnsk111/ui-aesthetics-skill) 搭配使用。

## 功能

- 动手前先读现有代码、角色权限和组件库；绝不编造后端没有的数据或功能。
- 规定标准应用外壳：顶栏、按对象分组的左侧导航、面包屑、每页一个主操作。
- 为每个页面指定类型（列表、详情、创建/编辑、概览、设置），并给出对应模式。
- 优先使用表格和分隔线而非卡片网格，对按钮、表单、错误提示和破坏性操作有明确规则。
- 覆盖加载、首次空状态、无筛选结果、错误和无权限等数据状态。
- 在项目没有设计系统时提供中性的视觉基线，并包含响应式与无障碍检查。
- 最后附一份简短的交付前检查清单。

## 安装

### Claude Code

```bash
git clone https://github.com/ysnsk111/enterprise-console-ui-skill.git
mkdir -p ~/.claude/skills
cp -r enterprise-console-ui-skill/skills/enterprise-console-ui ~/.claude/skills/
```

如只想在单个项目中使用，请改为复制到该项目的 `.claude/skills/` 目录。

建议同时安装 [ui-aesthetics](https://github.com/ysnsk111/ui-aesthetics-skill)，效果更好。

### 其他智能体

将 `skills/enterprise-console-ui/SKILL.md` 作为智能体的技能说明使用，或将其内容改写为对应的项目规则格式（例如 `AGENTS.md` 或 `.cursor/rules`）。

## 仓库结构

```text
enterprise-console-ui-skill/
├── skills/
│   └── enterprise-console-ui/
│       └── SKILL.md
├── CHANGELOG.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

## 许可证

MIT，详见 [LICENSE](LICENSE)。
