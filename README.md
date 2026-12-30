# Binary Agent

**An end-to-end scientific agent for individualized binary-star orbital analysis at scale.**

面向双星解轨的端到端科研智能体，支持规模化逐源个性化分析。本仓库为架构与技术成果展示，不包含可执行的核心科学计算程序。

## Architecture / 系统架构

```mermaid
flowchart TD
    A[Target coordinates or observations] --> B[Coordinator]
    B --> C[Scientific context]
    B --> D[Spectroscopy and RV]
    B --> E[Photometry and SED]
    B --> F[Light curves and geometry]
    B --> G[Orbital timing]
    B --> H[Evolution planning]
    B --> I[Verification]
    C & D & E & F & G & H --> I
    I --> J[Evidence and scientific report]
    I --> K[Structured task state]
    K --> B
```

One coordinator organizes seven professional modules and 18 analysis stages. The model selects and reviews scientific actions, numerical tools execute calculations, and structured records preserve task progress, evidence, uncertainty and intermediate products. The system supports long-running tasks and resumption across sessions.

| Module | Responsibility |
| --- | --- |
| Sci | Target identification, observation discovery, scientific context and reporting |
| Spec | Spectroscopy, atmospheric properties and radial velocity |
| Phot | Spectral energy distribution and photometric constraints |
| LC | Light-curve modeling and orbital geometry |
| Time | Period, epoch and timing analysis |
| Evol | Stellar-evolution planning and readiness |
| Ver | Evidence verification, cross-checks and correction |

## Scientific motivation / 科学意义

Traditional binary-star analysis requires individualized expert judgment about observations, candidate periods, physical models and result verification. Binary Agent combines language-model reasoning, domain knowledge and scientific calculation to scale that source-by-source process, rather than merely applying a fixed statistic to a catalog.

## Five layers / 五层架构

- **Model:** scientific reasoning and action selection.
- **Knowledge:** reusable professional guidance and physical constraints.
- **Tools:** numerical calculations and diagnostic visualization.
- **Memory:** task progress, evidence references and artifact index.
- **Orchestration:** stage ordering, review and recovery.

## Implementation access / 源码获取

This repository is a public technical showcase, not an open-source software release. No separate open-source license is granted. For access to implementation or authorized technical review, please contact the author **JZY-Naoc** via GitHub.

如需获取核心实现或进行进一步技术审阅，请联系作者。
