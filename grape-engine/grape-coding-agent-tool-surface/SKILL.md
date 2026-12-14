---
name: grape-coding-agent-tool-surface
description: 回答 grape coding agent 能力面问题时用：引擎不传 --agent 不裁剪，工具面=宿主 opencode 默认 agent 面（含全部已配 MCP）；general 子代理无派生工具，二层嵌套 opencode 可 CLI 桥接、codex 硬拒。
license: UNLICENSED
compatibility: goalev-v0
metadata:
  published_from: grape-demo@snapshot-2026-12-15
  goal_version: 3
  status: formal
  supersedes: ""
  domain: grape-engine
allowed-tools: []
---

# grape-coding-agent-tool-surface

## 条件化规则

若被问 grape coding agent 的工具面或子代理能力，则按执行链作答：引擎以 `opencode run --format json --dangerously-skip-permissions`（prompt 走 stdin、不传 `--agent`、不注入工具面配置）驱动，工具面 = 宿主 opencode 默认 agent 的面（含全部已配 MCP 工具）。general 子代理的工具面不含派生工具（嵌套深度受 agent 类型工具集限制）：二层嵌套 opencode 引擎可经 CLI 桥接（`opencode run` 同款形态）实现，codex 引擎用 `multi_agent_v1__spawn_agent` 派生且二层被拒（tool not visible in current session）。

## 适用边界

- 工具清单属版本敏感口径：随宿主 MCP 配置与服务端版本变化即变，回答须带时效标注〔版本敏感〕。
- 子会话血缘可核验：opencode 引擎经 `~/.local/share/opencode/opencode.db` 的 `session_v2.parent_id` 直查。

## 反例/失效场景

双引擎对照实证（2026-12-14，探针计数 7=真值）：opencode 一层原生 subagent 工具派生、二层 CLI 桥接成功；codex 一层 spawn_agent 派生、二层硬拒〔Direct〕。

## 证据链

- gitcode:yanchengyu/grape-subagent-probe Issue #1/#2（双 PR probe-report.md 全文）
- /home/yanchengyu/grape/src/domains/runtime/engine/opencode.py（build_args 无 --agent）

### 来源情境快照（运维蒸馏型）

- 触发指令原文：用户裁决「2」——跑 Phase 1 端到端探针（此前 Phase 0 已用 grape 同款调用形态跑通桥接探针：子代理计数 7=真值、子会话 parent_id 挂钩）
- 关键动作与核验序列：建仓推基线（含真值文件 data/sample.txt 整词 the=7）→ host_repo 纳管 → set_repo_scene 预配 → 建单 #1/#2 → 专属 worker 认领 → coding 节点双引擎执行 → DB 血缘核验（session_v2.parent_id）
- 关键输出：#1 opencode 引擎子会话 ses_d8d73650…（agent=general、parent_id 挂在 coding 会话下）计数 7；#2 codex 引擎 multi_agent_v1__spawn_agent 派生 Hubble 子代理计数 7；二层嵌套 opencode 走 CLI 桥接成功、codex 被拒（tool not visible in current session）；双 PR probe-report.md 第 1 节工具清单含 subagent 工具名
