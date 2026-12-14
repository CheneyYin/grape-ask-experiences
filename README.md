# grape-ask-experiences

grape-ask agent 的领域经验技能包——由 [goalev](https://github.com/CheneyYin/goalev) 从 grape-demo 工作仓 formal 区发布的单向快照（014 发布出口）。

## 安装

```
npx skills add CheneyYin/grape-ask-experiences
```

## 内容（4 卡，domain 分层）

| 域 | 卡 | 触发场景 |
|---|---|---|
| grape-credentials | grape-credential-tier-precedence | grape 401/token 失效排查：三档 ONCE>env>file |
| grape-scene | grape-scene-readback-resolution | 判断 issue 走哪条流水线链：scene_id 是解析值 |
| grape-engine | grape-coding-agent-tool-surface | grape CLI 编排 coding agent 的工具面边界 |
| grape-worker-ops | grape-dedicated-worker-install-guard | 专属 worker 分仓安装隔离护栏 |

## 溯源

每卡 metadata.published_from 记来源仓与快照时刻；goalev 闭环内修改不回写本仓，重发布=新快照。
