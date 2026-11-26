# Agent Note: 全局启用的技能默认对智能体启用

Status: implemented

[English](2026-11-26-skill-global-enablement-defaults-to-agents.md) | 中文

## Problem

设置 → 技能 页显示某个本地技能已全局启用，但所有智能体的技能列表都把它标记为已禁用。该技能没有 `agent_skill` 记录，而默认规则只对内置技能回退为启用。输入框的技能菜单与会话的技能白名单都读取智能体级别的值，因此即使库级开关显示为开启，智能体既看不到也无法调用这个技能。

## Decision

当某个智能体对某技能没有 `agent_skill` 记录时，继承全局开关：全局启用的技能对该智能体启用，全局禁用的技能仍然不出现在智能体的技能目录里。智能体显式保存的 `true` 或 `false` 记录依然优先于继承值。这把原先只对内置技能生效的默认规则扩展到所有技能，因此在接纳、安装或切换全局开关时都不写入关联记录。

## Alternatives considered

- 在技能被接纳或全局开关变化时，为每个智能体写入 `agent_skill` 记录。这会产生大量记录写入，遗漏之后创建的智能体，并可能在切换全局开关时覆盖智能体显式保存的选择。
- 保持两级启用行为、只补充文档。技能仍会在设置里显示为已启用，却没有任何智能体能使用——正是被报告的状态。
- 只对 `source === 'local'` 修改回退规则。系统安装与市场安装同样可能缺少智能体级别的记录，按来源区分只是把同样的缺口留在一条人为边界之后。

## Consequences

- 全局启用的市场技能与系统技能，现在对所有未显式设置状态的智能体默认启用，包括之后创建的智能体。希望某技能只在一个智能体上启用的用户，需要在其他智能体上把它关掉。
- 全局开关不再只是「在智能体编辑窗口里列出该技能」，而是「默认对所有智能体启用」。网站的技能指南已按新规则更新。
- MCP `update_agent` 配置工具仍以实际启用的技能集合为基准。当对话传入 `skillIds` 时，工具用传入的 ID 替换非内置技能的选择、保留已启用的内置技能，因此一次对话驱动的改动可能把未被点名的继承技能关掉。
- 关闭全局开关仍然不会卸载任何内容；在关闭前显式写入的智能体级选择，在重新打开后依然有效。

## Verification

- Regression — `src/main/ai/skills/__tests__/SkillService.test.ts` 的「enables a globally enabled local skill for an agent that has no per-agent row」用例在改动前返回 `isEnabled: false`，改动后通过。
- Regression — 同一文件的「hides a globally disabled local skill and preserves its per-agent opt-out when re-enabled」用例覆盖全局过滤，且显式关闭的选择在开关恢复后仍然优先。
- Regression — 同一文件中的内置技能显式关闭用例、以及已接纳目录的重导入用例（直接路径与 junction）仍然通过，说明保留安装路径的行为未变。
- Regression — 聚焦运行的 Vitest：`SkillService.test.ts`、`AgentService.test.ts`、`settingsBuilder.test.ts`、`agentConfigTools.integration.test.ts`、`skills.test.ts` 共 5 个文件、476 个用例、0 失败。
- Regression — `agentConfigTools.integration.test.ts` 的「rejects a reviewed update if skill bindings change independently before it writes」现在用显式关闭作为独立变更；被审核的写入依然被拒绝，描述字段未被修改。
- Regression — `oxfmt --check`、`oxlint`、`eslint` 在改动的源码与测试文件上通过。
