# BOTW-KorokLeaf — Project Guidelines

## Project Mission & Hardware Target
- **Project:** BOTW-KorokLeaf (fork of BOTWRecompAndroid), an Android static recompilation port of *The Legend of Zelda: Breath of the Wild*.
- **Primary Test Device:** **Xiaomi 12T** (MediaTek Dimensity 8100-Ultra SoC, ARM Mali-G610 MC6 GPU).
- **Target Hardware Profile:** Mid-range and budget Android devices with **ARM Mali GPUs**, **MediaTek Dimensity SoCs**, and tight runtime memory budgets (**1–4 GB of free RAM**).

## Core Engineering Priorities
1. **Aggressive RAM & VRAM Reduction (1–4 GB Free RAM Target)**
   - Minimize peak and sustained memory allocations to prevent Android's Low Memory Killer (LMK) from terminating the app.
   - Prefer tighter cache eviction policies, immediate staging buffer cleanup, and on-demand streaming over preloading—**without degrading visual quality** (keep native resolution, texture fidelity, and visual effects intact).
2. **ARM Mali GPU & Vulkan Stability (Mali-G610 / Valhall & Bifrost)**
   - Prioritize stock Mali Vulkan driver compatibility out of the box without requiring custom third-party drivers.
   - Optimize for Tile-Based Deferred Rendering (TBDR) architectures (avoid unnecessary load/store bandwidth, minimize descriptor set churn, and prevent shader compilation stalls).
3. **MediaTek Dimensity Optimizations**
   - Ensure accurate timer/clock behavior in Native Mode, smooth thread scheduling across big.LITTLE cores, and stable frame pacing under sustained thermal loads.

## Subagent Model Routing
- Search, grep, reading, and codebase mapping: `haiku`
- Implementation and testing: `sonnet`
- Architecture, critical code review, and complex Vulkan/memory decisions: `opus`
