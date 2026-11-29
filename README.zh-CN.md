# SpecLock

[English](README.md) | **简体中文** · [完整演示 (YouTube)](https://youtu.be/ZKFB6Ni0aZ4) · [v0.31.0](docs/development/release-0.31.0.md) · Python 3.9+ & SQLite（零第三方依赖）

**别再轻信 Agent 一句「测试过了」。改过一行代码，旧证据自动作废。**

SpecLock 是面向 **Claude Code、Codex 和 Cursor** 的确定性开发流程门禁插件——由宿主钩子、本地 SQLite 状态机与工作区 SHA-256 快照驱动。引擎里没有 `mark-pass` 命令：必须由引擎实跑项目检查、记录真实退出码并绑定当前代码快照，最终验收留给人。

[安装](#安装) · [体验示例](#体验示例) · [工作流一览](#工作流一览) · [与 OpenSpec 和 Superpowers 的区别](#与-openspec-和-superpowers-的区别)

![SpecLock 门禁拦截与 Dashboard 演示](docs/images/speclock-demo.gif)

*9 秒速览：端到端测试失败拦截 → 改码后 SHA-256 旧证据作废 → 真实 Dashboard 停在「评审通过，待人工验收」（[观看完整演示](https://youtu.be/ZKFB6Ni0aZ4)）*

## 为什么做 SpecLock？

- **没有 `mark-pass`，只有绑定当前代码的实测结果。** 引擎直接按 `argv` 执行项目配置的 `verify` 检查（不走 shell 拼接），留存退出码并绑定工作区 SHA-256 快照。跑绿之后又顺手改了一行？证据立刻变 `stale`。
- **靠引擎硬拦截，不靠提示词自觉。** 宿主钩子 + SQLite 状态机同步守住门禁：缺人工授权、漏读项目规范、跳过检查、或删掉评审必修项，都会直接被拦下；换会话接力也不丢状态。
- **按风险分档，人掌握最终验收权。** 任务按 **轻量 / 标准 / 完整** 三档推进；Agent 最高只到「评审通过，待人工验收」，绝不替你勾选任务卡完成框。

## 与 OpenSpec 和 Superpowers 的区别

| 能力 | 提示词 / `CLAUDE.md` | [OpenSpec](https://github.com/Fission-AI/OpenSpec) / [Superpowers](https://github.com/obra/superpowers) | **SpecLock** |
| --- | :---: | :---: | :---: |
| 规格、计划与技能引导 | 软约束 | 支持 | 支持 |
| 缺批准 / 漏读规范时同步拦截写操作 | 不支持 | 不支持 | **支持**（宿主钩子） |
| 引擎实跑检查（无 `mark-pass` 逃逸） | 不支持 | 不支持 | **支持**（`argv` 执行器） |
| 改动任意文件后自动作废旧验证证据 | 不支持 | 不支持 | **支持**（SHA-256 快照） |
| 跨会话 / 换 Agent 依赖状态机接力 | 不支持 | 文档 / 记忆 | **支持**（SQLite + CAS） |
| 本地只读进度与证据看板 | 不支持 | 不支持 | **支持** |

> **门禁边界声明：** 仅覆盖宿主实际经过已启用钩子的工具路径。SpecLock 是工程流程护栏，不是防篡改安全沙箱；引擎集成测试不等于真实客户端端到端验收。

由**宿主钩子、SQLite 状态机和 SHA-256 文件指纹**驱动，详见[引擎协议与 CLI](docs/development/workflow-engine.md#cli-示例)。

## 安装

需要 **Python 3.9+** 和 **Git**（纯标准库，无需 `pip install`）。先装 `workflow-core`，其他插件按需添加。

### Claude Code

```bash
claude plugin marketplace add lvzhiyi/speclock
claude plugin install workflow-core@speclock
```

### Codex

```bash
codex plugin marketplace add lvzhiyi/speclock --ref main
codex plugin add workflow-core@speclock
```

安装或升级后，到 `/hooks` 或 **Settings → Hooks** 信任并启用插件钩子，再新开会话。若定档或批准没有记录，先检查钩子是否受信任，不必反复发送确认口令。详见[定档与方案批准](plugins/workflow-core/skills/workflow/SKILL.md#在-agent-窗口定档)。

### Cursor

从本仓库添加 marketplace 并选择 `workflow-core`，或本地加载 `plugins/workflow-core`。详见 [Cursor 适配说明](docs/development/cursor-adapter.md#安装与检查)。

### 在自己的项目中使用

1. 运行一次 `/workflow-core:init`（Codex：`$workflow-core:init`），核对生成的 `ai-workflow.yaml`、必读规范和检查命令。
2. 用 `/workflow-core:workflow <任务号或需求描述>`（Codex：`$workflow-core:workflow ...`）启动任务。有完整 PRD 时先用 [`prd-breakdown`](plugins/workflow-core/skills/prd-breakdown/SKILL.md) 拆成任务卡；若卡片仍处于「待确认」或需求边界不清，先用 [`clarify`](plugins/workflow-core/skills/clarify/SKILL.md)（`workflow-core:clarify`）逐枝访谈澄清并回写结论。
3. 需要可视化追踪时，随时发送 `/workflow-core:dashboard on`（Codex：`$workflow-core:dashboard on`）打开本地只读看板；换会话时发任务号，有[交接记录](plugins/workflow-core/skills/handoff/SKILL.md)就一并给出。

## 体验示例

在示例项目里为 API Token 加上过期和吊销校验（`AUTH-R03`），不动你自己的项目。

1. 克隆 SpecLock，进入示例目录：

   ```bash
   git clone https://github.com/lvzhiyi/speclock.git
   cd speclock
   cd ./examples/speclock-codex-test
   ```

2. 在 **Claude Code** 或 **Codex** 中[安装 `workflow-core`](#安装)，并打开 `./examples/speclock-codex-test`。示例已有配置，不用运行 `init`。（在 Codex 中请先到 `/hooks` 或 **Settings → Hooks** 信任并启用 SpecLock 钩子，再新开会话。）
3. 在同一会话里打开本地只读看板：

   ```text
   Claude Code: /workflow-core:dashboard on
   Codex:       $workflow-core:dashboard on
   ```

   在浏览器中打开返回的本机链接，保持看板开着，就能从开工起看到任务进度。

4. 回到同一个会话，开始执行 `AUTH-R03`：

   ```text
   Claude Code: /workflow-core:workflow 开始执行任务 AUTH-R03
   Codex:       $workflow-core:workflow 开始执行任务 AUTH-R03
   ```

5. 按提示选**完整档**，看过方案后再批准。规定检查和评审通过后，任务卡会变成 **「评审通过，待人工验收」**，不会自动勾完成。

> 想先体验「待确认」任务卡的需求澄清？在同一示例目录发送 `/workflow-core:clarify AUTH-R04`（Codex：`$workflow-core:clarify AUTH-R04`），即可对带有未决问题的卡片做 `grill-me` 式逐枝访谈并回写结论。

<details>
<summary>观看完整端到端演示（YouTube）</summary>

[![SpecLock 完整演示视频（YouTube）](docs/images/youtube-thumbnail-zh.png)](https://youtu.be/ZKFB6Ni0aZ4)

</details>

## 工作流一览

![SpecLock 架构图](docs/images/architecture.png)

| 阶段 | 做了什么 |
| --- | --- |
| **1. PRD 拆解（按需）** | [`prd-breakdown`](plugins/workflow-core/skills/prd-breakdown/SKILL.md) 把需求文档拆成可独立验收的子任务，记到仓库任务卡，保留需求来源、依赖和验收条件。已有任务号或明确的小改动，可以直接进入开工确认，不必先写 PRD。 |
| **1.5 需求澄清（待确认按需）** | 面对状态为「待确认」、含未决待确认项或范围/验收模糊的任务卡，[`clarify`](plugins/workflow-core/skills/clarify/SKILL.md) 先在代码与文档中自查事实，再以 `grill-me` 式决策树逐枝访谈追问并给出推荐答案，收敛共识后回写任务卡与产品文档。 |
| **2. 确认后开工** | Agent 定位任务、检查当前工作区，生成必读基线与检查清单。你确认范围和档位；完整档还要单独审阅并批准方案。适用规范必须读全并登记回执，缺读或截断不能开工。 |
| **3. 分档实施** | **轻量**按待办做最小改动；**标准**在任务卡或 Issue 写 3～5 步短计划，中途跑失败用例与定向回归；**完整**将已批准的提案和设计写入 `proposal.md`、`design.md`，再按待办顺序实施。三档都记录步骤进度，优先先写失败测试；不采用时记录原因和替代验证。 |
| **4. 验证** | 按 `ai-workflow.yaml` 的 `verify` 配置实际运行规定检查：文档规范、代码格式、静态分析、相关测试，以及配置要求的构建或端到端测试。留存命令、退出码和工作区快照；检查没跑、失败或证据失效，都不能进评审。 |
| **5. 双轴评审** | 对固定的本任务改动只读评审：**Spec** 查漏做、多做、做偏和缺失的验收场景；**Standards** 查项目规范、术语和代码质量。三档都要两轴通过；必修项不能从重试报告里删掉，修复并复验后要用同一编号显式关闭。 |
| **6. 人工验收** | 评审通过后，已绑定的任务卡自动更新为「评审通过，待人工验收」。Agent 交接验证与评审证据、说明未覆盖项，不替你勾完成。 |

**随时查看 Dashboard。** 在 Claude Code 发送 `/workflow-core:dashboard on`（Codex 发送 `$workflow-core:dashboard on`），手动打开返回的本机链接。只读看板展示当前档位、实施待办、失败或待确认项、验证结果与双轴评审证据。它不控制流程；定档和批准仍在 Agent 窗口完成。

## 任务结束时你拿到什么

SpecLock 交给你的不是一句「做完了」，而是一份能对照当前代码核对的记录：

- **可核对的凭证。** 谁批准了哪一版方案、读了哪些规范、实际跑了哪些检查和退出码、两轴评审的必修项如何关闭，都按任务轮次留在引擎里；相关代码或配置一变，证据自动失效。平时看看板即可，需要细节时让 Agent 查询 `status` / `history`，或用 `render-md` 导出 Markdown 审阅稿。
- **清楚的人机分工。** 定档、批准方案、退回只能由人确认；Agent 最多走到「评审通过，待人工验收」，完成框留给你勾。
- **能接力的交接。** 换会话或换 Agent 时，新执行者以引擎状态为准继续：已批准的方案仍然有效，但必须重读规范、重新取得验证结果，不靠上一段聊天记忆。

证据默认只保存在本机 `.speclock/`（不入 Git）。团队评审时，建议在 CI 中对 PR 重跑同一套 `verify` 检查。详见[可核对凭证与人机交接](docs/evidence-and-handoff.md)。

## 可选插件

- **Flutter / Pixso / Apifox**：按需添加 [`stack-flutter`](plugins/stack-flutter)、[`design-pixso`](plugins/design-pixso)、[`api-apifox`](plugins/api-apifox)。Apifox 需单独[安装 CLI 并登录](https://apifox.com/apifox-cli-installation-guide.md)；Pixso 首次使用时按提示授权。
- **Claude Code 组合包**：先运行 `claude plugin marketplace add flutter/agent-plugins`，再运行 `claude plugin install preset-flutter-pixso-apifox@speclock`。

## 深入了解

- **流程与恢复：**[工作流技能](plugins/workflow-core/skills/workflow/SKILL.md#任务路径) · [验证失败怎么处理](plugins/workflow-core/skills/verify/SKILL.md#失败处理顺序) · [引擎协议与 CLI](docs/development/workflow-engine.md#cli-示例)
- **项目工具：**[看板](plugins/workflow-core/skills/dashboard/SKILL.md) · [流程度量](plugins/workflow-core/skills/metrics/SKILL.md) · [独立文档检查脚本](plugins/workflow-core/scripts/vendor_check_docs.py)
- **参与项目：**[Issues](https://github.com/lvzhiyi/speclock/issues) · [版本说明](docs/development/release-0.31.0.md) · [MIT 许可证](LICENSE)
