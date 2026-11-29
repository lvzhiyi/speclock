# SpecLock

**English** | [简体中文](README.zh-CN.md) · [Full walkthrough (YouTube)](https://youtu.be/ZKFB6Ni0aZ4) · [v0.31.0](docs/development/release-0.31.0.md) · Python 3.9+ & SQLite (zero third-party deps)

**Stop coding agents from claiming "tests passed" on stale or unverified code.**

SpecLock is a deterministic workflow gate for **Claude Code, Codex, and Cursor** — backed by host hooks, a local SQLite state machine, and SHA-256 workspace snapshots. There is no `mark-pass` command: the engine runs your checks itself, invalidates receipts the moment a file changes, and leaves final acceptance to a human.

[Install](#install) · [Try the example](#try-it-without-touching-your-repo) · [Workflow at a glance](#workflow-at-a-glance) · [How it compares](#how-it-compares)

![SpecLock Gate Interception and Dashboard Demo](docs/images/speclock-demo.en.gif)

*9-second preview: failed E2E check blocks progress → editing a file invalidates the SHA-256 receipt → live read-only Dashboard waits for human acceptance ([Watch full walkthrough](https://youtu.be/ZKFB6Ni0aZ4)).*

## Why SpecLock?

- **No `mark-pass` — only real check exits bound to current code.** SpecLock runs your configured `verify` commands directly (`argv`, no shell strings), records exit codes, and binds them to a SHA-256 snapshot of your workspace. Edit one more file after a green run? The receipt turns `stale` automatically.
- **Hard gates, not polite prompts.** Host hooks + a SQLite state machine block unapproved edits, unread project standards, skipped checks, and silently dropped review findings — and survive session handoffs.
- **Right-sized process, human sign-off.** Scope work into **Light / Standard / Full** tiers. Agents stop at *Review Passed, Pending Human Acceptance* — they never check off your task card.

## How it compares

| Capability | Prompts / `CLAUDE.md` | [OpenSpec](https://github.com/Fission-AI/OpenSpec) / [Superpowers](https://github.com/obra/superpowers) | **SpecLock** |
| --- | :---: | :---: | :---: |
| Spec, planning & skill guidance | Soft | Yes | Yes |
| Blocks edits before approval / reading standards | No | No | **Yes** (host hooks) |
| Runs checks itself (no `mark-pass` escape) | No | No | **Yes** (`argv` runner) |
| Auto-invalidates receipts on any file edit | No | No | **Yes** (SHA-256 snapshot) |
| Survives session / agent handoff via state machine | No | Docs / memory | **Yes** (SQLite + CAS) |
| Local read-only progress & evidence dashboard | No | No | **Yes** |

> **Scope honesty:** Hooks guard the tool paths routed through enabled host callbacks. SpecLock is an engineering workflow gate, not a tamper-proof security sandbox. Integration tests do not replace a full test in a real client session.

Powered by **host hooks, a SQLite state machine, and SHA-256 file fingerprints**. See the [engine protocol and CLI](docs/development/workflow-engine.md#cli-示例).

## Install

Requires **Python 3.9+** and **Git** (stdlib only, no `pip install`). Start with `workflow-core`; optional plugins can be added later.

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

After installing or updating in Codex, trust and enable the plugin's hooks in `/hooks` or **Settings → Hooks** and start a new session. If confirmations are not recorded, check hook trust before retrying; see [tier selection and approval](plugins/workflow-core/skills/workflow/SKILL.md#在-agent-窗口定档).

### Cursor

Add this repo as a marketplace and select `workflow-core`, or load `plugins/workflow-core` locally. See the [Cursor adapter guide](docs/development/cursor-adapter.md#安装与检查).

### Use in your own repo

1. Run `/workflow-core:init` (Codex: `$workflow-core:init`) once to generate and review `ai-workflow.yaml`, required standards, and check commands.
2. Start any task with `/workflow-core:workflow <task ID or short request>` (Codex: `$workflow-core:workflow ...`). For a full PRD, run [`prd-breakdown`](plugins/workflow-core/skills/prd-breakdown/SKILL.md) first; for cards marked pending confirmation or with unclear scope, run [`clarify`](plugins/workflow-core/skills/clarify/SKILL.md) (`workflow-core:clarify`) first to converge decisions and update the card.
3. Optional: open the live local dashboard anytime with `/workflow-core:dashboard on` (Codex: `$workflow-core:dashboard on`). For an interrupted task, give the next session its task ID and [handoff notes](plugins/workflow-core/skills/handoff/SKILL.md), if available.

## Try it without touching your repo

Try adding token expiry and revocation (`AUTH-R03`) in an example project, without touching your own code.

1. Clone SpecLock and enter the example directory:

   ```bash
   git clone https://github.com/lvzhiyi/speclock.git
   cd speclock
   cd ./examples/speclock-codex-test
   ```

2. [Install `workflow-core`](#install) in **Claude Code** or **Codex**, and open `./examples/speclock-codex-test`. The example is already configured; skip `init`. (In Codex, trust and enable the SpecLock hooks in `/hooks` or **Settings → Hooks** and start a new session.)
3. Open the read-only local Dashboard in the session:

   ```text
   Claude Code: /workflow-core:dashboard on
   Codex:       $workflow-core:dashboard on
   ```

   Open the returned local URL in your browser and leave the dashboard open to follow the task from the start.

4. Return to the same session and start `AUTH-R03`:

   ```text
   Claude Code: /workflow-core:workflow Run AUTH-R03
   Codex:       $workflow-core:workflow Run AUTH-R03
   ```

5. Confirm the **Full** tier and approve the proposal after reviewing it. Once the required checks and review pass, the task card will say **Review Passed, Pending Human Acceptance**. It will not be checked off automatically.

> Want to test requirement clarification first? Send `/workflow-core:clarify AUTH-R04` (Codex: `$workflow-core:clarify AUTH-R04`) in the same example directory to walk through a `grill-me`-style decision-tree interview on a pending-clarification card before kicking off implementation.

<details>
<summary>Watch the full end-to-end walkthrough on YouTube</summary>

[![SpecLock Full Walkthrough on YouTube](docs/images/youtube-thumbnail-en.png)](https://youtu.be/ZKFB6Ni0aZ4)

</details>

## Workflow at a glance

![SpecLock Architecture](docs/images/architecture.en.png)

| Stage | What happens |
| --- | --- |
| **1. Break down a PRD (optional)** | [`prd-breakdown`](plugins/workflow-core/skills/prd-breakdown/SKILL.md) turns a product requirements document into independently testable tasks, with source references, dependencies, and acceptance criteria in repository task cards. Have an existing task or a well-scoped small edit? Go straight to confirmation. |
| **1.5 Clarify requirements (when pending)** | For task cards marked pending confirmation or carrying unresolved questions or ambiguous scope/acceptance, [`clarify`](plugins/workflow-core/skills/clarify/SKILL.md) investigates existing code and docs first, then interviews branch by branch along a decision tree (`grill-me` style) with recommended answers and writes the confirmed conclusions back to the card and product docs before kickoff. |
| **2. Confirm and start** | The agent locates the task, checks the workspace, and builds the required-reading and verification lists. You confirm scope and tier, and separately review and approve the proposal for a Full task. The engine records receipts for required reading; missing or truncated reads block implementation. |
| **3. Implement by tier** | **Light:** make the smallest change that satisfies the todo. **Standard:** use a 3–5 step plan in the existing card or issue, and run failing cases and targeted regression tests along the way. **Full:** save the approved proposal and design as `proposal.md` and `design.md`, then work through the ordered todos. All tiers track step completion and prefer writing a failing test first; if that is not appropriate, record why and what will be checked instead. |
| **4. Verify** | Run the checks specified under `verify` in `ai-workflow.yaml`: documentation rules, formatting, static analysis, relevant tests, and any required builds or end-to-end tests. Record commands, exit codes, and the workspace snapshot. A missing, failed, or stale check blocks review. |
| **5. Review on two axes** | Review a fixed set of task changes without editing code. **Spec** checks for missing, extra, or incorrect behavior and gaps in acceptance coverage. **Standards** checks project conventions, terminology, and code quality. Every tier must pass both; after fixing and re-verifying, explicitly close each required finding by the same ID instead of dropping it from the report. |
| **6. Hand off for human acceptance** | When review passes, a linked task card is updated to “review passed, awaiting human acceptance.” The agent hands over the evidence and coverage gaps without checking off the card. |

**Open the Dashboard at any time.** Send `/workflow-core:dashboard on` in Claude Code (or `$workflow-core:dashboard on` in Codex), then open the local URL it returns. The read-only dashboard shows the tier, implementation todos, failures or open decisions, verification results, and review evidence. Confirmations and approvals still happen in the agent's chat.

## What you get at the end of a task

SpecLock does not leave you with just "done." You get a record you can check against the current code:

- **Verifiable evidence.** Who approved which version of the proposal, which standards were read, which checks actually ran and their exit codes, and how required review findings were closed are all stored per task round. Changes to relevant code or configuration invalidate the evidence automatically. Use the dashboard day to day; for details, ask the agent for `status` / `history`, or export a Markdown review with `render-md`.
- **A clear split between people and agents.** Only a person can confirm the tier, approve a proposal, or send a task back. The agent stops at "review passed, awaiting human acceptance"; you check off the card.
- **Handoffs that survive a new session.** A new session or agent resumes from the engine state, not from chat memory: approved proposals stay valid, but it must reread the standards and earn fresh verification results.

Evidence is stored locally in `.speclock/` and is not committed. For team review, rerun the same `verify` checks on the PR in CI. See [Verifiable evidence and handoffs](docs/evidence-and-handoff.md) (Chinese).

## More

- **Workflow reference:** [Workflow skill](plugins/workflow-core/skills/workflow/SKILL.md#任务路径) · [Handling failed checks](plugins/workflow-core/skills/verify/SKILL.md#失败处理顺序) · [Engine protocol and CLI](docs/development/workflow-engine.md#cli-示例)
- **Project tools:** [Read-only dashboard](plugins/workflow-core/skills/dashboard/SKILL.md) · [Local metrics](plugins/workflow-core/skills/metrics/SKILL.md) · [Standalone doc checker](plugins/workflow-core/scripts/vendor_check_docs.py)
- **Optional plugins:** [`stack-flutter`](plugins/stack-flutter), [`design-pixso`](plugins/design-pixso), and [`api-apifox`](plugins/api-apifox). Claude Code can install the [combined preset](README.zh-CN.md#可选插件).
- **Project links:** [Issues](https://github.com/lvzhiyi/speclock/issues) · [Release notes](docs/development/release-0.31.0.md) · [MIT License](LICENSE)
