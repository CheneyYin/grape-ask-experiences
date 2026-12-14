---
name: grape-credential-tier-precedence
description: grape 调用 401 或怀疑 token 失效时用：凭据三档 ONCE>env>file，env 坏 token 会静默覆盖 file 好 token；doctor 全绿不等于 token 有效，auth/me 才验鉴权——按此序先清 env 再验。
license: UNLICENSED
compatibility: goalev-v0
metadata:
  published_from: grape-demo@snapshot-2026-12-15
  goal_version: 3
  status: formal
  reason: ""
  supersedes: ""
  domain: grape-credentials
allowed-tools: []
---

# grape-credential-tier-precedence

## 条件化规则

若 grape 侧调用出现 401 或凭据疑失效，则按三档定位当前生效档：`GRAPE_API_TOKEN_ONCE`（runtime）> `GRAPE_API_TOKEN`（env）> `GRAPE_AUTH_FILE` / `~/.grape/config.json`（file）。env 档坏 token 会静默覆盖 file 档好 token，排查先清 env 再验；doctor --probe 全绿不构成 token 有效的证据，以 auth/me 凭据有效性或只读真调（`grape_list_my_issues`）为准。

## 适用边界

- stdio MCP 连接器（无 env 注入）走 file 档，CLI 会话走 env 档——两侧分开排查。
- `GRAPE_AUTH_FILE` 只是 file 档换路径，不是第四档。
- 403 是通道语义边界（见各工具描述），不按凭据失效排查。

## 反例/失效场景

失败轨迹（2026-12-14 实测）：doctor 全绿若被当作凭据有效即误判——auth/me 才验出真实账户；env 坏 token 的症状是「调用 401 而 doctor 显示已配置」，症状与根因分离〔Direct〕。

## 证据链

- runbook#S1（凭据落位与凭据链口径）
- verify-runbook.sh P1（file 档生效断言）/ P2（env 覆盖断言）
- https://www.grapedev.cn/app/#account/profile（Key 签发页）

### 来源情境快照（运维蒸馏型，凭据脱敏）

- 触发指令原文：「参考如下指定配置grape mcp：【第 1 步 · 配置凭证】……export GRAPE_BASE_URL=https://www.grapedev.cn / export GRAPE_API_TOKEN=grape_<redacted>」（token 随指令提供，本卡一律脱敏）
- 关键动作与核验序列：auth init 写 file 档（~/.grape/config.json）→ bashrc 写 env 档 → doctor --probe（全绿，[!!] 仅其他宿主条目）→ 真调核验 grape_list_my_issues(status=processing)
- 关键输出：doctor 行「凭据有效性（GET /api/auth/me）: ok（token 有效，用户：CheneyYin）」；真调返回 huaweicloud-open-mcp #10 processing——token 有效性与可用性由真调证实，非由 doctor 全绿证实
