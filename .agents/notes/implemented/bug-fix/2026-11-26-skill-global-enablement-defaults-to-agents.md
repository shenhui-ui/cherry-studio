# Agent Note: Enable globally enabled Skills for Agents by default

Status: implemented

English | [中文](2026-11-26-skill-global-enablement-defaults-to-agents.zh.md)

## Problem

Settings → Skills showed a local Skill as globally enabled, but the Agent skill list reported it as disabled for every Agent. The Skill had no `agent_skill` row, and the projection only defaulted built-in Skills to enabled. The composer Skill menu and the session Skill whitelist both read the Agent-level value, so an Agent could neither see nor call the Skill even though the library switch said it was on.

## Decision

When an Agent has no `agent_skill` row for a Skill, the Agent inherits the global switch: a globally enabled Skill is enabled for that Agent, and globally disabled Skills stay excluded from the Agent catalog. An explicit per-Agent `true` or `false` row still takes precedence over the inherited value. This extends the projection default that previously applied to built-in Skills only, so no join rows are written on adoption, install, or global toggles.

## Alternatives considered

- Write an `agent_skill` row for every Agent when a Skill is adopted or its global switch changes. This churns rows, misses Agents created later, and can overwrite explicit per-Agent choices on a global toggle.
- Keep the two-level behaviour and document it only. A Skill would keep showing as enabled in Settings while no Agent could use it — the reported state.
- Change the fallback only for `source === 'local'`. System and marketplace installs can also lack a per-Agent row, so the source split would leave the same gap behind an arbitrary boundary.

## Consequences

- Globally enabled marketplace and system Skills now start enabled for every Agent without an explicit choice, including Agents created later. A user who wants a Skill on one Agent must turn it off on the other Agents.
- The global switch no longer means "only list the Skill in the Agent edit picker"; it means "enabled everywhere by default". The website Skills guide describes the new rule.
- The MCP `update_agent` config tool keeps the effective enabled Skill set as its baseline. When a conversation supplies `skillIds`, the tool replaces the non-built-in selection with the supplied IDs and retains already-enabled built-in Skills, so a conversation-driven change can switch off inherited Skills that were not named.
- Turning the global switch off still does not uninstall anything, and an explicit per-Agent choice written before the switch was turned off survives turning it back on.

## Verification

- Regression — `src/main/ai/skills/__tests__/SkillService.test.ts` "enables a globally enabled local skill for an agent that has no per-agent row" reports `isEnabled: false` before the change and passes after it.
- Regression — `src/main/ai/skills/__tests__/SkillService.test.ts` "hides a globally disabled local skill and preserves its per-agent opt-out when re-enabled" covers the global filter, and the explicit opt-out still wins after the switch is restored.
- Regression — The built-in opt-out case and the adopted-directory re-import cases (direct path and junction) in the same file still pass, so the preserved-install-path behaviour is unchanged.
- Regression — Focused Vitest run over `SkillService.test.ts`, `AgentService.test.ts`, `settingsBuilder.test.ts`, `agentConfigTools.integration.test.ts`, and `skills.test.ts`: 5 files, 476 tests, 0 failures.
- Regression — `agentConfigTools.integration.test.ts` "rejects a reviewed update if skill bindings change independently before it writes" now performs its independent change as an explicit opt-out; the reviewed write is still rejected and the description is not modified.
- Regression — `oxfmt --check`, `oxlint`, and `eslint` pass on the touched source and test files.
