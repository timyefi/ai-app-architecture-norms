# 投研 AI 应用架构规范仓库

> 把投研 AI 应用的架构规范放在一起：Skill 2.0 静态编写规范 → Skill 3.0 自训练架构 → 任务实现与评估规范；并索引既有的 Skill 与系统架构仓库。

**版本**：2026-12-22  
**定位**：应用架构规范仓。本仓库只放规范与规范图；具体实现、系统架构手册与工程工具放在下层仓库。

## 三份规范

| 规范 | 定位 | 回答的问题 |
|---|---|---|
| [自训练架构规范 V1.0（Skill 3.0 训练架构）](自训练架构规范_V1.0.md) | 训练架构 | 人机如何分工、状态如何共享、反馈如何经过回检与验证写回 Skill |
| [Skill 2.0 规范 V1.0](Skill_2.0_规范_V1.0.md) | 静态编写规范 | 一个 Skill 如何组织数据来源、逻辑层、判断层 |
| [任务实现与评估规范 V1.0](任务实现与评估规范_V1.0.md) | 任务实现与评估 | 一项具体任务如何运行、如何评估、如何判断改进是否有效 |

三份规范的关系：

- **Skill 2.0** 是静态三层结构：数据来源、逻辑层、判断层。三层缺一不可。
- **Skill 3.0** 在 Skill 2.0 的三层结构上增加反馈、回检、验证、写回与治理，形成持续训练的母 Skill。
- **任务实现与评估规范**把架构原则和 Skill 结构落到具体任务；调度、工具、模型、样本、评分与审批由它规定，不写进架构规范。

## 规范层级与仓库地图

| 层级 | 内容 | 仓库 / 入口 |
|---|---|---|
| **L0 应用架构规范** | 三份规范、两张规范图 | 本仓库 |
| **L1 Skill 2.0 / 3.0 实现参考** | Skill 2.0 模块化中间件；数据、逻辑、判断三层实践 | [skill20-arch](https://github.com/timyefi/skill20-arch)、[research-skills](https://github.com/timyefi/research-skills) |
| **L2 系统架构手册** | 各个研究系统的技术架构与模块契约 | [financial-analyzer-arch](https://github.com/timyefi/financial-analyzer-arch)、[meta-backtest-arch](https://github.com/timyefi/meta-backtest-arch)、[meta-local-memory-arch](https://github.com/timyefi/meta-local-memory-arch)、[credit-spread-db-arch](https://github.com/timyefi/credit-spread-db-arch)、[liquidity-db-arch](https://github.com/timyefi/liquidity-db-arch)、[convertible-bond-db-arch](https://github.com/timyefi/convertible-bond-db-arch)、[fund-duration-db-arch](https://github.com/timyefi/fund-duration-db-arch)、[gfqh-meta-skill-arch](https://github.com/timyefi/gfqh-meta-skill-arch) |
| **L3 工程与发布** | 部署、建站、研究工程入口 | [dsh-deploy-portable-manual](https://github.com/timyefi/dsh-deploy-portable-manual)、[research-site-forge](https://github.com/timyefi/research-site-forge)、[timyefi.github.io](https://github.com/timyefi/timyefi.github.io)、[timyefi](https://github.com/timyefi/timyefi) |

## 两张规范图

![图 A 自训练架构图：Skill 2.0 静态规范 → 动态训练 → Skill 3.0 训练架构](figures/norm_architecture.png)

![图 B 自训练概念图：Skill 3.0 的训练回路，信息如何变成能力](figures/norm_concept.png)

## 与既有仓库的关系

- `skill20-arch` 原有的六类模块、五层中间件、IN/OUT/DEP 契约，作为 Skill 2.0 的**推荐实现**保留；强制结构以《Skill 2.0 规范 V1.0》为准。
- `research-skills` 的数据、逻辑、判断三层实践，是本仓库 Skill 2.0 规范的重要来源。
- L2 的系统架构手册是这套规范在各研究系统中的实现实例；它们可以引用本仓库的规范，但不在本仓库内重复维护。
- `skill20-arch` 仓库不再存放本规范；入口统一到本仓库。

## 许可

文档采用 CC BY-NC 4.0；非商业用途免费，商业用途需另行授权。详见 [LICENSE](LICENSE)。
