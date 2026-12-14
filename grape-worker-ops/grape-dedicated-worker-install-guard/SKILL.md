---
name: grape-dedicated-worker-install-guard
description: 拉专属 worker 时用：必带 --dir 独立目录且装前备份全局 ~/.grape/——install 写全局 runtime.env/worker.pid 会覆盖旧实例凭据；被覆盖死掉的 worker 走 grape_worker_onboard 重签发恢复，免 WebUI。
license: UNLICENSED
compatibility: goalev-v0
metadata:
  published_from: grape-demo@snapshot-2026-12-15
  goal_version: 3
  status: formal
  reason: ""
  supersedes: ""
  domain: grape-worker-ops
allowed-tools: []
---

# grape-dedicated-worker-install-guard

## 条件化规则

若要为仓库或凭据拉专属 worker，则安装命令必带 `--dir <独立目录>` 与 `--device <设备名>`，且装前备份全局 `~/.grape/`（runtime.env 与 worker.pid）——install 脚本写全局共享路径，新实例会覆盖旧实例凭据。旧 worker 被覆盖后 token 已丢失，恢复用 `grape_worker_onboard` 重新签发 rta_ 重装（MCP 工具面可完成，不依赖 WebUI）；global scope 凭据只能从 admin console 签发，user scope 两渠道均可。

## 适用边界

- 同机多实例机制（目录哈希 unit 名 + 注册表）只保护进程边界，不保护全局 env 文件。
- rta_ 凭据只展示一次，须即时落盘保存。
- 安装属用户决策层动作：token/目录/设备名确认后再执行。

## 反例/失效场景

失败轨迹（2026-12-14 实测）：安装新实例后旧 ~/grape worker 整棵进程树消失（无崩溃痕迹、根因未完全归因），全局 runtime.env 被覆盖导致旧 token 丢失、无法原地复活——只能重签发重装〔Direct〕。

## 证据链

- runbook#S2（装前两件事 / 恢复路径 / 坑位）

### 来源情境快照（运维蒸馏型，凭据脱敏）

- 触发指令原文：「你需要为该仓库拉起一个专属worker(即本地进程) curl -fsSL https://www.grapedev.cn/api/runtime/install | bash -s -- --token rta_<redacted> --server https://www.grapedev.cn」（rta_ 实值脱敏）
- 关键动作与核验序列：先读 install 脚本核实停止逻辑按目录隔离 → 用户命令基础上加 `--dir ~/grape-worker-probe --device ecs-hd-ai-work-probe` 执行 → whoami 验凭据（credential_id 1001015、scope=user、凭据名 ai-worker-00-0001）→ 日志验 RuntimeAgent registered → Dependency check OK for task=… agent=vod 出现（认领成功实证）
- 关键输出与失败轨迹：安装输出「Runtime config written to /home/yanchengyu/.grape/runtime.env」——全局共享路径被新实例覆盖；旧 ~/grape worker（runtimes 18320/18322）进程树随后消失（无崩溃痕迹、根因未完全归因）；旧 rta_ token 丢失不可原地复活 → 恢复走 grape_worker_onboard 重签发（独立佐证：该工具生成 runtime 凭据并给出安装命令、免 WebUI，同日实测确认）
