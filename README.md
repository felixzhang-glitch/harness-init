# harness-init

一个 Qoder / Claude Code 可用的 Agent Skill，用于初始化项目 Harness（AGENTS.md + docs 文档体系 + 标准目录），让 vibe coding 的多轮 Agent 开发有稳定的上下文锚点，不偏离目标。

## 功能

- 空仓库模式：一次性收集项目名、技术栈、核心功能等信息后，生成 `lib/` `bin/` `conf/` `logs/` `docs/` 标准目录和全套文档骨架
- 二开模式：先读代码再写文档，按实际目录结构生成 `AGENTS.md` 代码地图，`docs/` 只补缺失项、不覆盖已有文件
- 不确定项统一标 `TODO: 待补充`，结束时输出待补清单，不编造内容

## 触发方式

对 Agent 说以下任意一种：

- 初始化项目骨架
- 初始化 harness
- harness-init
- 给项目补 AGENTS.md 和 docs
- 搭一套项目文档体系

## 目录结构

```
harness-init/
├── SKILL.md                  # Skill 定义与工作流
└── templates/                # 生成文档所用的模板
    ├── AGENTS.md
    ├── docs/                 # PRODUCT / DESIGN / TEST / CHANGES 等
    └── references/           # 第三方依赖与外部 API 条目模板
```

## 安装

将整个目录复制到 Agent 的 skills 目录（如 `~/.qoder/skills/` 或项目的 `.claude/skills/`）即可。

## 生成的文档体系

| 文件 | 用途 |
|---|---|
| `AGENTS.md` | 项目入口：定位、代码地图、构建/运行/测试命令 |
| `docs/PRODUCT.md` | 产品定位与核心功能 |
| `docs/DESIGN.md` | 架构与技术决策 |
| `docs/TEST.md` | 测试要点与用例映射 |
| `docs/CHANGES.md` | 需求变更记录（倒序） |
| `docs/QUALITY_SCORE.md` | 质量打分基线 |
| `docs/SECURITY.md` | 安全约束 |
| `docs/RELIABILITY.md` | 可靠性与容错 |
| `docs/FRONTEND.md` | 前端规范（如适用） |
| `docs/db.md` | 数据库设计（有数据库时） |
| `docs/references/` | 第三方依赖 / 外部 API 条目 |

## License

MIT
