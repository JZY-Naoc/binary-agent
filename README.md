# Binary Agent

[中文](README.zh-CN.md) | [Architecture](README.md#architecture) | [Source access](src/README.md)

**An end-to-end scientific agent for individualized binary-star orbital analysis at scale.**

This public repository is a technical portfolio and architecture showcase. The production implementation, scientific decision rules and runnable astronomical fitting code are maintained privately. Selected source may be provided by the author for authorized technical review; please contact the repository owner.

![Binary Agent overview](workflow-overview.en.svg)

![Roche surfaces](roche-surfaces.en.svg)

## Why Binary Agent?

Traditional binary-star analysis requires expert decisions at each source: identifying the target, selecting observations, interpreting spectra, establishing candidate orbital periods, choosing physical models and verifying the results. Binary Agent combines a language model, domain-specific workflows and scientific computing tools to scale this individualized process instead of merely applying a fixed statistic to a large catalog.

## Architecture

One coordinator organizes seven scientific modules and 18 analysis stages. The language model chooses and reviews actions; numerical tools perform calculations, and structured records preserve observations, decisions, evidence and uncertainty. The modular workflow supports resumption across sessions and can adapt the analysis to the available observations.

![Module map](mind-map.en.svg)

| Module | Responsibility |
|---|---|
| Sci | Target identification, observation discovery, scientific context and report |
| Spec | Spectroscopy, atmospheric properties and radial-velocity measurements |
| Phot | Spectral energy distribution and photometric constraints |
| LC | Light-curve modeling and orbital geometry |
| Time | Period, epoch and timing analysis |
| Evol | Stellar-evolution planning and readiness |
| Ver | Evidence verification, cross-checks, and correction |

[Source placeholders](src/README.md)

## Selected validation examples

| Detached binary: AI Phe | Contact binary: DK Cyg |
| --- | --- |
| ![AI Phe benchmark](ai-phe-q.png) | ![DK Cyg benchmark](dk-cyg-contact.png) |

These figures illustrate the geometry and observational validation workflow. The production fitting routines and reproduction scripts are not included in the public showcase.

## Traceability

![Single-target structure](single-source-layout.en.svg)

The system records the task state, evidence and data-product index rather than relying only on a model's conversational context. These records support review and continuation of long-running scientific tasks.

## Access and license

This is a public showcase, **not an open-source software release**. No separate open-source license is granted. For access to the withheld implementation or authorized technical review, please contact **JZY-Naoc** through GitHub. 
