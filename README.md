# Research Agent Skills

从 orbitforecast 提炼的跨项目科研协作技能。每个 `skills/<name>/SKILL.md`
是可单独分发的技能，不依赖原仓库的路径、任务记录或主机。

| 技能 | 适用任务 |
|---|---|
| `research-agent-collaboration` | 有相互依赖实现或独立验收需求的多智能体协作 |
| `bounded-research-workflow` | 组织一次有明确问题和资源范围的探索或确认实验 |
| `reliable-research-runs` | 长计算、断点恢复、远端回收和运行故障诊断 |
| `research-context-maintenance` | 整理当前入口、实验索引和可追溯历史 |

## 使用

选择所需技能，将对应整个文件夹放入目标工具支持的技能目录。
对支持 `.agents/skills` 的项目，可复制到项目的 `.agents/skills/<name>`。
也可以让代理直接读取指定 `SKILL.md`。工具支持的路径及权限以目标环境为准。

在新项目中先填写 `research-agent-collaboration/assets/AGENTS.md` 的项目路径，
再选用对应工作包模板。角色和模型路由分开维护，型号与推理档由目标项目填写。
工作流文件描述协作方法，真正并行、隔离和模型路由仍需要宿主工具支持。

## 维护

用一条真实的新项目任务验证技能是否减少等待和返修。发现重复问题时，定点修正
相应技能。以实际完成时间、科学有效性和可复现性评估效果。
原项目的任务批准、服务器权限和资源预算由各项目自行确定。
首版已整理为独立仓库，尚未选择公开分发许可证。
