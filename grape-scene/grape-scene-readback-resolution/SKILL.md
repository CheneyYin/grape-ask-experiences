---
name: grape-scene-readback-resolution
description: 判断 issue 走哪条流水线时用：CLI detail --json-out 的 scene_id 是解析值（issue 绑定→issue 表→dev_scene 回退），面板节点数与场景列不可信；set_repo_scene 只影响后续新建单不追溯已建单。
license: UNLICENSED
compatibility: goalev-v0
metadata:
  published_from: grape-demo@snapshot-2026-12-15
  goal_version: 3
  status: formal
  supersedes: ""
  domain: grape-scene
allowed-tools: []
---

# grape-scene-readback-resolution

## 条件化规则

若需判断某 issue 当前走哪条流水线链，则以 CLI `grape issues detail --owner O --repo R --number N --json-out` 的 `scene_id` 字段为准——它是解析值（读链：issue 级绑定 → issue 表 → dev_scene 回退，服务端 Issue #415 口径；VOD 推荐完成后亦写回绑定）。`set_repo_scene` 只影响后续新建且未显式选场景的 issue，不追溯已建单。面板「N/1 节点」是阶段视图、`grape_list_managed_repos` 场景列恒空，均不可作判据。

## 适用边界

- 判断「这条单当前走哪条链」可靠；判断「建单时快照绑定了什么」会被 dev_scene 回退值误导（回读显示的是当前解析值而非建单时刻）。
- 无显式场景且解析不到时走智能推荐，可落 vod 单节点场景〔Supported：grape-remote 技能「平台知识速查」节 vod 单节点 completed 合法性条——vod 判定测试验证类时不转 spec 不发起 A2A；核验路径：/home/yanchengyu/.config/opencode/skills/grape-remote/SKILL.md〕。

## 反例/失效场景

探针 issue #1 建于 dev_scene 设置之前，detail 显示的 scene_id 是回退值而非建单快照——「快照真值」误读实证〔Direct〕。

## 证据链

- runbook#S3（权威回读条目）
- /home/yanchengyu/grape/src/api/session_store.py `get_issue_scene`（Issue #415 回退链）
- gitcode:yanchengyu/grape-subagent-probe Issue #1（回退值实证）

### 来源情境快照（运维蒸馏型）

- 触发指令原文：无单条触发——面板「0/1 节点」显示引发「快照了单节点场景」误判排查（本轮快照即为该误判的修正过程）
- 关键动作与核验序列：建单 #1（dev_scene 设置前）→ 面板误读 → grape issues detail --json-out 回读 scene_id=custom-1ecd5280 → 源码核读 get_issue_scene 回退链 → 设 dev_scene 后建单 #2 同法回读对照
- 关键输出：两单 scene_id 均解析为 custom-1ecd5280（五节点链）；面板「N/1 节点」为阶段视图；#1 显示值含 dev_scene 回退（建于设置前、回读为当前解析值非建单时刻快照）
