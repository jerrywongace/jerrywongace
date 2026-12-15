# Antigravity Skills & Plugins · AI 开源工作台

本主页用于集中记录与维护日常使用的 **Antigravity 插件（Plugins）**、**全量技能库（Skills）** 以及收藏复刻的 **高星 AI 开源项目仓库**。

---

## 01 // 已安装插件 · PLUGINS

| 插件名称 | 来源 / 版本 | 功能说明与使用备注 |
| :--- | :--- | :--- |
| **Figma** | `antigravity-plugins-partners` · `v2.2.239` | 打通 Figma 设计稿与代码双向工程流，支持设计还原、组件库 Token 同步、Code Connect 映射、3D/动效/Shader 及 FigJam 流程图生成（内含 18 个专项技能）。 |
| **Gmail** | `antigravity-plugins-official` · `v0.0.8` | 接入 Gmail 命令行工具，支持邮件检索、摘要读取、标签管理、草稿编写与自动发送。 |
| **Swarm** | `内置启用` | 多智能体并发协同编排，适合将大型工程拆解为多个子任务并行推进。 |

### Figma 插件专项技能清单（18 项）
| 技能名称 | 用途备注 |
| :--- | :--- |
| `figma-use` | 在 Figma 文件上下文中执行插件 API 脚本（读写节点、变量、自动布局等前置必加载）。 |
| `figma-design-to-code` | 将 Figma 设计稿精准还原为前端代码（调用 `get_design_context` 前置必加载）。 |
| `figma-generate-design` | 将应用页面、弹窗、看板或代码布局反向生成并写入 Figma 画板。 |
| `figma-generate-library` | 从代码库构建或更新规范化的 Figma Design System（Variables、Variants、暗黑模式）。 |
| `figma-generate-diagram` | 在 FigJam 中生成流程图、系统架构图、时序图、ER 图与状态机。 |
| `figma-code-connect` | 创建并维护 `.figma.ts` / `.figma.js` 映射文件，连接 Figma 组件与真实代码片段。 |
| `figma-code-workflows` | 将本地项目、HTML 或 GitHub 仓库导入 Figma（可编辑图层 / 可运行代码层）。 |
| `figma-create-new-file` | 新建 Figma Design、FigJam 或 Slides 文件。 |
| `figma-3d-transforms` | 为图层添加透视、Z 轴旋转、等距视角（Isometric）与视差 3D 变换。 |
| `figma-implement-motion` | 将 Figma 中的动效与关键帧参数转化为生产级前端动画代码。 |
| `figma-use-motion` | 通过 `use_figma` 为节点编写关键帧、缓动曲线与时间轴动画。 |
| `figma-shaders` | 编写或修改 Figma 自定义程序化着色器（Shader）与材质填充效果。 |
| `figma-swiftui` | 实现 SwiftUI 与 Figma 之间的双向设计/代码转换。 |
| `figma-spec` | 创建、阅读或评审独立及嵌入式的 Figma Spec（PRD / RFC / 需求文档）。 |
| `figma-generative-plugins` | 创建、调试或扩展可复用的生成式 Figma 插件。 |
| `figma-weave-workflows` | 构建与编排 Figma Weave AI 工作流节点图（DAG 管道）。 |
| `figma-use-figjam` | 在 FigJam 白板环境下操作便签、连线与协作节点。 |
| `figma-use-slides` | 在 Figma Slides 幻灯片环境下编辑页面与演示内容。 |

---

## 02 // 扩展与内置技能库 · SKILLS

### 1. 前端设计与视觉规范（Design & Frontend）
| 技能名称 | 来源 | 用途备注 |
| :--- | :--- | :--- |
| `frontend-design` | 扩展安装 | 构建新界面或重构 UI 时提供有辨识度的视觉方向与排版约束，杜绝模板味。 |
| `impeccable` | 扩展安装 | 对网站、后台看板、组件库与设计系统（`DESIGN.md`）做设计审计、重构与细节抛光。 |
| `web-design-guidelines` | 扩展安装 | 按 Web 界面规范审查可访问性（a11y）、交互体验与工程最佳实践。 |
| `generative_ui` | 本地化适配 | 在对话中内联渲染交互式 HTML 小组件或生成独立可视化页面（架构图、数据面板等）。 |

### 2. 产品策划与需求拆解（Product & Strategy）
| 技能名称 | 来源 | 用途备注 |
| :--- | :--- | :--- |
| `pm-create-prd` | 扩展安装 | 快速输出精简、可直接决策的 8 段式 PRD（产品需求文档）。 |
| `pm-product-strategy` | 扩展安装 | 用 9 宫格画布梳理产品愿景、受众、成本、增长路径与竞争壁垒。 |
| `pm-value-proposition` | 扩展安装 | 基于 JTBD（待办任务）6 要素框架提炼产品价值主张。 |

### 3. 自动化编排与多智能体协同（Workflow & Swarm）
| 技能名称 | 来源 | 用途备注 |
| :--- | :--- | :--- |
| `run-workflow` | 本地化适配 | 用 Python 脚本编排 `parallel` / `pipeline` / `phase` 多智能体并发工作流。 |
| `automation` | 本地化适配 | 设计并创建定时或周期性后台自动化任务（Cron 调度、定期汇总与提醒）。 |
| `native_swarm` | 内置核心 | 原生 Swarm 协同模式基础规范与任务分派机制。 |
| `native_swarm_coordination` | 内置核心 | Swarm 协调者调度策略、进度汇总与冲突处理指南。 |
| `native_swarm_sizing` | 内置核心 | 依据任务复杂度动态评估并分配 Swarm 并发 Worker 数量。 |
| `swarm_pane` | 内置核心 | 维护 Swarm UI 概览面板的目标、分组进度与可视化时间线。 |
| `swarm_monitor` | 内置核心 | Swarm 定时巡检监控，识别阻塞节点并唤醒对应成员推进。 |
| `swarm_narrator` | 内置核心 | 将 Swarm 多智能体协作过程提炼为清晰易读的阶段播报。 |

### 4. 系统扩展、开发与生态工具（Tooling & Ecosystem）
| 技能名称 | 来源 | 用途备注 |
| :--- | :--- | :--- |
| `find-skills` | `vercel-labs/skills` | 按需求检索并安装社区开源 Agent Skills，持续扩展能力边界。 |
| `permissioned-github` | 本地化适配 | 规范 `gh` CLI 与 GitHub 权限申请流程，保障仓库交互安全可控。 |
| `conversations` | 内置核心 | 通过 HTTP+JSON 接口编程管理本地会话（创建、检索、重命名、归档、置顶等）。 |
| `mcp-app-development` | 内置核心 | 构建、主题化、打包与调试带交互式 UI 的 MCP App。 |
| `agy-customizations` | 本地化适配 | Antigravity 自定义体系（Skill / Rule / Plugin / Hook / MCP）加载优先级与开发指南。 |
| `antigravity_guide` | 本地化适配 | Antigravity CLI、IDE、Python SDK 与斜杠命令完整参考手册。 |
| `plugin` | 本地化适配 | 将零散技能、规则、MCP 与钩子打包为单一命名空间插件，实现一键安装与启停。 |
| `migrate-workflows` | 本地化适配 | 自动将旧版工作流（Workflows）迁移为现代 Skill 规范并归档旧文件。 |
| `migrate-agent-settings` | 内置核心 | 从 Claude Code / Codex / Cursor / Gemini CLI 一键迁移配置到 Antigravity 插件。 |
| `ui-plugin-navigation` | 本地化适配 | 发现与当前任务匹配的 UI 插件面板并生成快捷跳转入口。 |

---

## 03 // AI 开源仓库收藏 · FORKED AI REPOS

以下高星 AI 开源项目已同步 Fork 至本账号 [Repositories](https://github.com/jerrywongace?tab=repositories) 便于研究、二开与归档：

- **Agent 框架与工程实践**：[`hermes-agent`](https://github.com/jerrywongace/hermes-agent) · [`Agent-Reach`](https://github.com/jerrywongace/Agent-Reach) · [`ai-agent-book`](https://github.com/jerrywongace/ai-agent-book)
- **工作流、RAG 与 MCP 生态**：[`dify`](https://github.com/jerrywongace/dify) · [`awesome-llm-apps`](https://github.com/jerrywongace/awesome-llm-apps) · [`servers`](https://github.com/jerrywongace/servers)（MCP Reference Servers）
- **AI 编程与浏览器自动化**：[`learn-claude-code`](https://github.com/jerrywongace/learn-claude-code) · [`browser-use`](https://github.com/jerrywongace/browser-use)
