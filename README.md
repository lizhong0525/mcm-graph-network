# mcm-graph-network · 图与网络建模技能

面向大学生数学建模竞赛（CUMCM）的**图和网络建模方法论**技能：把题目抽象成节点和边，求解路径、连通、流、匹配、遍历、中心性、社区、传播等问题。

> 赛题出现路线规划、管道/线路铺设、交通网络、物流配送、通信网络、社交/人际关系网络、病毒或消息在网络上的传播、工序安排与关键路径、选址时适用。

## 内容结构

- 触发场景与边界分流（与 mcm-optimization / mcm-ode / mcm-prob-stats 的分工）
- 分步工作流程（每步带完成判据）：抽象成图 → 问题归类 → 选算法（复杂度意识）→ 建模求解 → 验证 → 可视化与结果解释 → 论文呈现
- 「问题形态 → 方法」映射表（核心路由）
- 方法库：最短路、最小生成树、最大流/最小割、匹配、遍历（邮递员/TSP）、中心性、社区发现、网络传播、网络计划（关键路径）、随机图
- Python networkx 代码模板
- 常见陷阱表与完成检查清单

## 使用方式

把 `SKILL.md` 放入 DSH 技能目录（Windows）：

```
C:\Users\<用户名>\.dsh\skills\mcm-graph-network\SKILL.md
```

新会话中自动生效：遇到网络/路径/连接类题目会自动触发，也可显式说「使用图和网络建模技能」。

## 技能家族

| 技能 | 仓库 |
|---|---|
| 概率统计模型 | [mcm-prob-stats](https://github.com/lizhong0525/mcm-prob-stats) |
| 最优化方法建模 | [mcm-optimization](https://github.com/lizhong0525/mcm-optimization) |
| 图和网络建模 | [mcm-graph-network](https://github.com/lizhong0525/mcm-graph-network)（本仓库） |
| 数据挖掘方法 | [mcm-data-mining](https://github.com/lizhong0525/mcm-data-mining) |
| 常微分方程模型 | [mcm-ode](https://github.com/lizhong0525/mcm-ode) |
