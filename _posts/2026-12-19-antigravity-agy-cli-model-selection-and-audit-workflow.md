---
layout: post
title: "Google AI Ultra + agy CLI 模型选型与超大规模工程全量审计实战指南"
date: 2026-12-19 11:15:00 +0800
description: "系统梳理 Google AI Ultra 套餐下 agy CLI 各模型（Gemini Neon、Carbon、Helium、Hydrogen、Orchestrator 与 Claude Opus 5.5、Sonnet 5.5）的真实定位、推理强度与双配额池机制。结合地面站（Qt/QML）、地图库、飞控固件、电调固件、AIO 飞控硬件（嘉立创 EDA + easyeda-agent）与 C++ 中高级教程六大业务线给出精准选型矩阵，并详解 AIO 硬件全量检查、软件仓库全量审计及 PX4/QGC 级超大规模工程剖析的工业级多 Agent 编排工作流。"
tags: [AI, Agent, Antigravity, agy, Gemini, Claude]
categories: [AI]

# 以下默认false
math: true
mermaid: true
toc:
  sidebar: right
---

## 0. 一句话速查

- **日常开发与 EDA 工具联调默认配置**：`Orchestrator`（Planner 选 `Gemini Neon High`，Executor 选 `Gemini Helium High`），覆盖 70% 以上常规功能、驱动与 `easyeda-agent` 迭代。
- **飞控/电调核心底层、地图库硬核算法、硬件架构决策**：单模型直跑 `Gemini Neon (XHigh)` 或 `Gemini Carbon (High)`，关键改动前用 `Claude Opus 5.5 (High)` 做跨家族对抗审计；极难深水区 Bug 直接开 `/boost`。
- **C++ 中高级工程师培训教程**：`Gemini Neon (High)` 吃全书结构与一致性审查，`Claude Opus 5.5` / `Sonnet 5.5` 执笔与润色（走独立 Claude 池），`Gemini Helium` 配合 `/swarm` 按章批量编译并跑 Sanitizer 验证示例代码。
- **全量检查与超大规模仓库剖析铁律**：确定性工具先抽数据/建图 → 高效模型分片并行广度扫描（Map）→ 旗舰长上下文模型跨模块合审（Reduce）→ 异构红队反证去噪（Verify）→ 结论与图谱落盘复用（Persist）。

---

## 1. Ultra 双配额池机制、模型定位与推理强度

### 1.1 Ultra 双配额池经济学

在 **Google AI Ultra + `agy` CLI** 下，7 个可选模型/模式背后对应 **两个相互独立的配额池**（均按 5 小时滚动窗口刷新并受周上限约束，可随时在交互界面运行 `/usage` 或在终端运行 `agy usage` 查看余量）：

1. **Gemini 共享配额池（`Neon` / `Carbon` / `Helium` / `Hydrogen`）**：四个第一方模型共用同一配额池，按 API 定价比例动态折算消耗。Ultra 提供的 Gemini 配额池非常充裕，且 **Neon 与 Helium 支持最高 512K 上下文**。
2. **Claude 独立配额池（`Claude Opus 5.5` / `Claude Sonnet 5.5`）**：**不消耗 Gemini 共享池**，走独立的第三方模型限额桶（在重度 Agent 循环或长链路 grep 下消耗较快）。

由此引申出 Ultra 用户的核心调度策略——**双池分流 + 异构交叉审计**：

- **Gemini 池**承担全仓读代码、512K 长手册/网表消化、高频工具调用与并发子代理扫描；
- **Claude 池**承担高纪律性精细重构、中文技术教程执笔，以及飞控/电调/硬件打样前的“第二视角红队复核”。

这样既能把 Ultra 的有效吞吐量近似翻倍，又能利用不同模型家族的盲区差异大幅降低系统性漏检。

### 1.2 七个模型/模式真实定位矩阵

通过 `agy models` 可见当前可用的全部模型与档位，各模型真实定位如下：

| 模型 / 模式           | 支持 Effort 档位                                                        | 核心优势与真实定位                                                                                                                                                                                              | 适用边界                                                                                                            |
| :-------------------- | :---------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| **Gemini Neon**       | `Low` / `Medium`（默认）/ `High` / `XHigh`                              | **综合编码主力旗舰**（512K 上下文）。针对复杂 Coding Agent 与安全编码专项优化；在多数实际多文件工程任务中可匹敌甚至略胜 Carbon，且端到端速度更快、单任务消耗较 Carbon 低约 20%–25%。                            | 绝大多数高难度开发、全仓骨架梳理、多模态 UI 排查（`Ctrl+V` 贴截图）的首选单模型。                                   |
| **Gemini Carbon**     | `Low` / `Medium`（默认）/ `High`（无 `XHigh`）                          | **重型极限推理旗舰**。为超长程复杂架构、硬核数学/物理/控制律推导、极深层并发与安全边界问题设计；速度较慢、在 Gemini 池中单位消耗最高。                                                                          | 仅用于“一步错全盘皆输”或 Neon 未能打穿的深水区硬骨头。                                                              |
| **Gemini Helium**     | `Low` / `Medium` / `High`（默认）/ `XHigh`                              | **新一代高速执行主力（Hydrogen 的全面升级替代者）**（512K 上下文）。与 Hydrogen 同定价档位，但输出 token 少约 40%、高推理速度快至 2x、重复读文件少约 54%，修改前会更主动标记未验证假设。                        | **首选 Orchestrator 执行器**、**`/swarm` 并发 Worker 主力**、高频工具调用、测试与分析脚本生成。                     |
| **Gemini Hydrogen**   | `Low` / `Medium`（默认）/ `High` / `XHigh`                              | 上一代高速执行模型。                                                                                                                                                                                            | 在速度、省配额和仓库纪律性上已被 Helium 全面超越，仅作极少数回归对照备选。                                          |
| **Orchestrator**      | 在 `/model` 内独立配置（`←/→` 选 Planner，`Tab` 选 Executor 与 effort） | **单轮内“规划—执行—遇阻回退—进度复核”双模型协作闭环**（不是简单的前置路由）。Planner 只读探索、出方案、验收进度；Executor 检索、改文件、编译测试；验证连败两次或遇未约定接口时自动把控制权交回 Planner 重规划。 | **日常 70%+ 编码与 EDA 操作的默认最佳形态**。支持同模型高低档配对（如 `Neon High` + `Neon Low`）或跨家族配对。      |
| **Claude Opus 5.5**   | `Low` / `Medium` / `High`（常开自适应思考，无 `XHigh`）                 | **终端执着派 & 手术刀重构 & 顶级技术写作**。擅长深度 grep/调用链追踪、大范围多文件重构且几乎不引入意外行为漂移；中文技术表达逻辑严密、克制自然。                                                                | 关键代码/硬件清单的红队复核、高要求跨文件重构、C++ 教程重难点执笔。避免用于漫无目的的全仓扫盲（烧 Claude 池很快）。 |
| **Claude Sonnet 5.5** | `Low` / `Medium` / `High`（常开自适应思考）                             | **高纪律、克制型执行器与写手**。改动精准、不乱动周边代码、文档润色自然。                                                                                                                                        | Claude 池日常主力；适合作为 Orchestrator 的高精度 Executor、Qt/QML 精细修改、C++ 教程常规章节编写与润色。           |

### 1.3 推理强度（Effort）分档法则

- **`Low`（极速/低消耗）**：单文件明确小改、修编译报错、补注释/格式、常规 Git/CMake 问答；也适合用作同模型 Orchestrator 的 Executor（如 `Neon High` 规划 + `Neon Low` 执行）。
- **`Medium`（日常甜蜜点）**：常规需求迭代、常见 Bug 修复、常规脚本/单测生成、中等复杂度技术文档起草。
- **`High`（工程严谨档）**：跨模块重构、复杂调试、接口与架构设计、Code Review、固件/硬件相关变更；也是 **Helium** 作为高可靠执行器或并发审计 Worker 的推荐默认档。
- **`XHigh`（仅 `Neon` / `Helium` / `Hydrogen` 支持）**：
  - `Neon XHigh`：飞控/电调/并发/渲染管线等高风险底层单模型攻坚主力，通常是速度、深度与配额的最佳上限；
  - `Helium XHigh`：需要较强推理又追求高吞吐的批量代码巡检、全仓测试生成与多代理并发扫描。

---

## 2. 六大业务线精准选型矩阵与日常组合拳

### 2.1 分业务场景选型总表

| 业务线 / 仓库                                       | 典型任务场景                                                                     | 推荐主力模型 / 组合                                                            | Effort                 | 独立复核 / 疑难升级                                                      | 关键避坑点                                                                                   |
| :-------------------------------------------------- | :------------------------------------------------------------------------------- | :----------------------------------------------------------------------------- | :--------------------- | :----------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- |
| **1. 地面站（Qt/QML）**                             | 日常新页面/功能 + C++ 后端联调                                                   | `Orchestrator`: `Neon` + `Helium`                                              | `Medium/High` + `High` | UI 错位直接 `Ctrl+V` 贴截图给 `Neon High`                                | 避免弱模型乱改 QML 属性绑定导致循环绑定或隐式重载                                            |
|                                                     | 精细 QML 组件微调 / 信号槽整理                                                   | `Sonnet 5.5` 或 `Neon`                                                         | `Medium`               | 全仓 QML 审计可用 `/swarm` + `Helium High`（配合 `qt-qml-review`）       | 善用独立 Claude 池分担前端日常精细改动                                                       |
|                                                     | 复杂多线程同步 / 场景图渲染卡顿                                                  | `Neon` 或 `Opus 5.5`                                                           | `XHigh` / `High`       | 卡住直接开 `/boost`                                                      | 必须配合本地编译 + 运行验证闭环                                                              |
| **2. 地图库（GIS/渲染）**                           | 坐标投影数学、LOD 接缝、R-tree/四叉树、渲染管线架构                              | `Carbon` 或 `Neon`                                                             | `High` / `XHigh`       | 算法边界对拍：`Opus 5.5 High`                                            | 浮点精度、跨 180° 经线、GPU 资源生命周期切忌降档                                             |
|                                                     | 新瓦片源/图层/缓存功能开发                                                       | `Orchestrator`: `Neon` + `Helium`（复杂内存逻辑换 `Neon Low` 或 `Sonnet 5.5`） | `High` + `High/Medium` | —                                                                        | 涉及复杂指针与缓存并发时，Executor 不可用过低档位                                            |
|                                                     | 边界单元测试 / Benchmark 批量生成                                                | `Helium`                                                                       | `High` / `XHigh`       | —                                                                        | 极省配额，可并发多任务跑                                                                     |
| **3. 飞控固件（RTOS/MCU）**                         | 控制律/EKF/姿态解算/Failsafe、ISR 与 DMA/Cache 一致性排错                        | **单模型直跑** `Carbon` 或 `Neon`（不走轻执行器）                              | `High` / `XHigh`       | **强制交叉审计**：`Opus 5.5 High`                                        | **零容忍静默 UB**，每一步都需最高推理，禁止低档盲改                                          |
|                                                     | 传感器驱动、MAVLink/协议栈、CMake/链接脚本                                       | `Orchestrator`: `Neon` + `Helium`（或 `Sonnet 5.5`）                           | `High` + `High/Medium` | 必须挂接交叉编译 + SITL / 单元测试                                       | 优先把芯片寄存器头文件与协议文档 `@` 进上下文                                                |
|                                                     | 读大段芯片参考手册 / 开源飞控源码对标                                            | `Neon`（512K 上下文）                                                          | `Medium` / `High`      | —                                                                        | 发挥 Gemini 512K 大窗口一次吃透优势                                                          |
| **4. 电调固件（BLDC/FOC）**                         | FOC/换相算法、定点 Q 格式防溢出、TIM/ADC/DMA 硬件触发时序、死区与过流保护        | **单模型直跑** `Carbon` 或 `Neon`                                              | `High` / `XHigh`       | **双模型复核**：`Opus 5.5 High` + 必要时 `/boost`                        | **错一位寄存器可能炸管**，严禁交给低 Effort 自动改写底层寄存器                               |
|                                                     | DShot/遥测协议、Bootloader、参数表                                               | `Orchestrator`: `Neon` + `Helium`                                              | `Medium/High` + `High` | `Sonnet 5.5 Medium`                                                      | 协议状态机一定要配主机端仿真/解析单测                                                        |
|                                                     | 示波器 CSV / 电流波形离线分析脚本                                                | `Helium`                                                                       | `Medium` / `High`      | —                                                                        | 快、准、几乎不占配额                                                                         |
| **5. AIO 飞控硬件（嘉立创 EDA + `easyeda-agent`）** | 架构设计、电源树、MCU 引脚/Timer/DMA/SPI 复用冲突矩阵、器件选型与热/电流裕量检查 | `Carbon` 或 `Neon`（512K 吃手册+BOM+原理图数据）                               | `High` / `XHigh`       | 打样前清单审计：`Opus 5.5 High`                                          | 硬件打样物理试错成本极高，前期评审宁慢勿漏                                                   |
|                                                     | `easyeda-agent` 高频原理图操作、布局布线、网络表回读、DRC 迭代修复               | `Orchestrator`: `Neon` + `Helium`                                              | `High` + `High`        | 高压大电流区 / 陀螺仪低噪供电复查切 `Neon XHigh` 或 `Opus 5.5 High`      | `Helium` 极契合 `easyeda-agent` 高频工具链：少重复读状态，DRC 连败会自动回退给 `Neon` 重规划 |
| **6. C++ 中高级培训教程**                           | 全书目录规划、全稿一致性/知识递进审查                                            | `Neon` 或 `Carbon`（512K 吃全书）                                              | `High`                 | —                                                                        | 一次载入多章查前后矛盾与术语漂移                                                             |
|                                                     | 核心重难点执笔（内存模型、并发、模板元编程、性能优化）                           | `Claude Opus 5.5`                                                              | `Medium` / `High`      | **语言律师勘误**：用 `Carbon High` / `Neon XHigh` 反向挑刺 UB 与标准条款 | 既吃独立 Claude 池，又保证高水平中文技术可读性                                               |
|                                                     | 常规章节扩写、文字润色、课后习题与解析                                           | `Claude Sonnet 5.5`                                                            | `Medium` / `High`      | —                                                                        | 产出稳定、废话少、行文自然                                                                   |
|                                                     | 全书示例代码批量编译 + ASan/UBSan/TSan 验证 + 格式扫描                           | `Helium`（配合 `/swarm` 按章并发）                                             | `Medium` / `High`      | —                                                                        | 确保示例代码 100% 可编译运行且无未定义行为                                                   |

### 2.2 四套高价值日常组合拳

1. **日常主力默认配置**：在 `agy` 中通过 `/model` 选 **Orchestrator**，Planner 设为 `Gemini Neon (High)`，按 `Tab` 将 Executor 从默认的 Hydrogen 改为 `Gemini Helium (High)`。如果正在改地图库复杂内存管理或飞控外设驱动且觉得执行细节偏粗，把 Executor 临时切为 `Neon (Low/Medium)` 或 `Sonnet 5.5 (Medium)`。
2. **高危底层“双家族交叉审计”**：先用 `Gemini Carbon (High)` 或 `Gemini Neon (XHigh)` 完成核心控制律、DMA/ISR 时序、FOC 定点运算或 AIO 电源/引脚矩阵设计；完成后另起干净上下文（或子代理）切到 `Claude Opus 5.5 (High)` 做对抗式 Review，专抓中断重入、定点数溢出、寄存器位域错配、DRC/电气隔离隐患。
3. **疑难深水区排障升级链**：单点极难 Bug（偶发 HardFault、多线程死锁、高转速失步）直接切 `Neon XHigh` / `Carbon High` 并开 `/boost`；可横向拆分的批量审查上 `/swarm`；跨天级大重构用 `/teamwork` 防止单会话上下文腐烂。
4. **`agy` CLI 效率习惯**：在 `/config` 开启状态栏 **Model quota** 和 **Quota reset time**；探索完大仓后先跑 `/compact` 压缩里程碑再切高档模型动手；在每个仓库根目录维护 `GEMINI.md` / `AGENTS.md`，写明交叉编译命令、SITL/单测入口、目标 MCU 约束与不可触碰的保护红线。

---

## 3. 全量检查与超大规模工程剖析的编排架构

在做 **全量 AIO 硬件审查**、**全量软件仓库审计**，以及 **PX4 / QGC 这类超大规模工程（数十万至上百万行代码）剖析** 时，最大的陷阱是直接把整个仓库丢给单一旗舰模型硬啃——结果往往是上下文稀释、AI 幻觉与误报淹没真实 Bug、5 小时配额半小时烧光。

工业级高覆盖率工作流的核心流水线如下：

```mermaid
flowchart LR
  S0["Stage 0: 确定性工具抽数据与建图 (零幻觉底座)"] --> S1["Stage 1: Helium/Neon 并行分片扫描 (Map)"]
  S1 --> S2["Stage 2: Carbon/Neon 512K 跨模块合审 (Reduce)"]
  S2 --> S3["Stage 3: Opus 5.5 红队反证去噪 (Verify)"]
  S3 --> S4["Stage 4: 报告/百科与图谱落盘复用 (Persist)"]
```

在 `agy` CLI 中，应根据任务规模选择对应编排形态：

| 编排形态                          | 适用场景                                                                    | Ultra 推荐角色模型配比                                                                                                         | 核心机制与优势                                                                                                                                    |
| :-------------------------------- | :-------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`/swarm`**（并行专职团队）      | 全量 AIO 硬件分域审查、自有软件仓库全量多维审计、PX4/QGC 重点子系统并行测绘 | Coordinator：`Neon (High)`<br>Workers：`Helium (High/XHigh)`（核心高危区用 `Neon High`）<br>Verifier：`Claude Opus 5.5 (High)` | 支持在 prompt 中**按角色指定不同模型**，Workers 走 Gemini 池、Verifier 走独立 Claude 池；共享消息板实时协同，单个成员限额暂停时可无缝换模型续跑。 |
| **`/teamwork`**（里程碑战役）     | 几十上百模块的跨天级全仓深度审计、PX4/QGC 完整架构手册编撰                  | `Sentinel` + `Project Orchestrator` + 内置 `Critic` / `Challenger` / `Auditor` 门禁                                            | 独立工作区（`~/teamwork_projects/`）+ 严格文件所有权 + 阶段对抗门禁，彻底杜绝长对话后半程质量劣化。                                               |
| **`run_workflow`**（Python 编排） | 对 20–50+ 个模块按统一模板执行机械化 Map-Reduce 扫描与聚合                  | 脚本并发扇出 `Helium (High)` 产结构化报告 → `Neon (XHigh)` / `Carbon (High)` 聚合                                              | 程序化保证 100% 模块覆盖率不遗漏，适合批量测绘 PX4/QGC 各子系统生成工程百科。                                                                     |
| **`/boost`**（深度单点攻坚）      | 审计终审捞出的 Top 1–3 最致命疑难 Bug 根因深挖                              | `Neon (XHigh)` 或 `Carbon (High)` 驱动 `DeepInvestigator`                                                                      | 多轮“假设 → 取证 → 反驳 → 再验证”对抗循环，专治单轮推理查不穿的底层暗坑。                                                                         |

---

## 4. 三大重型工作流实战拆解

### 4.1 全量检查 AIO 飞控硬件工程（嘉立创 EDA + `easyeda-agent`）

AIO 飞控的致命风险集中在 **4 合 1 大电流电调开关噪声耦合到敏感 IMU/MCU 模拟电源、MCU Timer/DMA/SPI 复用撞车、器件耐压与热裕量不足**。硬件审计严禁“看图猜连线”，必须坚持网表与参数实证：

1. **Stage 0 — 全量确定性回读（`Gemini Helium High` 或 `Neon Medium`）**
   - 通过 `easyeda-agent` 将工程完整事实导出到本地 `audit_hw/`：全量网表（Netlist）、BOM（含 LCSC 料号与关键电气参数）、MCU 全引脚网络映射表、PCB 层叠/关键铜皮与走线数据、最新全量 DRC 报告。
2. **Stage 1 — 分物理域并行全量核查（`/swarm`）**
   - Coordinator 设为 `Gemini Neon (High)`，按物理域拆 5 个 Worker（默认 `Gemini Helium High/XHigh`，电调/电源/MCU 核心域可用 `Neon High`）：
     - `@power-tree`：VBAT → Buck/LDO（BEC 5V/9V/3.3V）耐压与降额、上电时序、防反接/TVS/浪涌、电容直流偏置与封装耐压；
     - `@mcu-mux`：MCU 引脚与外设冲突矩阵（Timer 通道/DShot、DMA Stream 撞车、SPI/I2C 上拉、BOOT/NRST/SWD/晶振负载电容、VDDA/VREF 滤波）；
     - `@esc-stage`：MOSFET 耐压/Rds(on)、栅驱自举电容与死区/下拉、大电流路径铜厚与过孔载流、电流采样电阻功率与 Kelvin 走线；
     - `@sensors-io`：IMU/气压计独立 LDO 与远离高 di/dt 回路、OSD/图传/接收机串口与电平匹配、SPI 片选冲突；
     - `@pcb-dfm`：DRC 逐项归因、封装与实物焊盘匹配、丝印极性、安装孔/板边碳板短路禁区、散热过孔。
   - **防幻觉硬约束**：每条问题必须给出 **`位号 + 网络名 + 引脚号 + Datasheet 依据 + 严重度（P0/P1/P2）`**，无法核实的必须标 `UNVERIFIED`。
3. **Stage 2 — 系统级跨子域合审（`Gemini Carbon High` 或 `Neon XHigh`）**
   - 利用 512K 上下文一次吃进 5 份子报告与总网表摘要，专查**跨模块耦合隐患**：整板总功耗与温升、跨电源域电平倒灌、强弱地回流路径干扰、BOM 替代料一致性。
4. **Stage 3 — 打样前红队终审（`@verifier` 指定 `Claude Opus 5.5 High`）**
   - 在同一个 `/swarm` 中让 `Opus 5.5` 走独立 Claude 池，逐条回查所有 P0/P1 结论对应的网表和器件规格，剔除误报、补查漏项，输出最终《打样前 Sign-off 清单》。

### 4.2 全量审计自有软件代码仓库（架构、缺陷、功能 Bug）

适用于 **地面站（Qt/QML）、地图库、飞控固件、电调固件**。软件全量审计的核心矛盾是**控制 AI 误报率**，避免真 Bug 被淹没：

1. **Stage 0 — 静态工具链 + 知识图谱前置（零 LLM Token 扫盲）**
   - 用 `codebase-memory-mcp` 索引目标仓库（`index_repository` → `get_architecture`），拿到精确模块拓扑与调用图；
   - 先跑确定性静态分析：C/C++ 仓库跑编译器全告警 + `clang-tidy` / `cppcheck`；Qt6/QML 地面站直接调用 `qt-qml-review` skill（47+ 确定性规则 + `qmllint` + 6 个并发深度代理检查 Binding/Layout/Loader/Delegate/State/Performance）。
2. **Stage 1 — 按“架构 + 缺陷维度”切片并行审计（`/swarm`）**
   - Coordinator：`Gemini Neon (High)`；
   - Workers：常规仓库用 `Gemini Helium (High/XHigh)`；若审计 **飞控/电调核心控制律、ISR/DMA、死区保护**，将对应 Worker 升档为 `Gemini Neon (High/XHigh)`：
     - `@arch`：基于知识图谱查循环依赖、分层穿透、模块耦合、对象生命周期与所有权混乱；
     - `@concurrency`：锁序与死锁、ISR 与主循环共享变量、DMA Cache 一致性（如 Cortex-M7 DCache）、无锁内存序、Qt 跨线程信号槽与悬垂指针；
     - `@logic-edge`：对照功能/协议文档查状态机死路、Failsafe 异常切换、断链重连、定点/浮点溢出与 NaN 传播、地图投影跨边界/精度退化；
     - `@perf-res`：实时循环堆分配与抖动、内存/GPU 纹理/瓦片缓存泄漏、QML 重绘风暴。
3. **Stage 2 — 异构红队反证（`@verifier` 指定 `Claude Opus 5.5 High`）**
   - 铁律：**没有给出精确 `file:line` 调用链和可触发前置条件（Trigger Path）的 Bug 一律不准进最终报告**。`Opus 5.5` 顺着源码 grep 验真伪的能力极强，可砍掉 70% 以上 AI 虚报。
4. **Stage 3 — 致命缺陷深度解剖（`/boost`）**
   - 对终审确认最危险的 1–3 个深层缺陷，直接用 `/boost`（`DeepInvestigator`）做根因复现推演与最小侵入修复设计，验证无误后再单独开 `Orchestrator` 会话按优先级分批修复。

### 4.3 极限超大规模工程全量理解与参考（PX4 / QGC）

面对数十万到上百万行代码的 PX4（NuttX / uORB / EKF2 / 控制律 / 驱动）或 QGC（Qt / C++ / QML / MAVLink / 地图 / 视频），**切忌一次性泛读**，应按 5 步拆解为可复用的工程参考体系：

1. **Step 1 — 离线建图与枢纽识别**
   - 用 `codebase-memory-mcp` 建立全仓代码图谱，并可结合 `graphify` 做社区聚类与 God Nodes 识别，获得毫秒级的 `search_graph` / `trace_path` 能力，避免 Agent 在庞大目录中盲目 `grep`。
2. **Step 2 — 测绘“架构脊梁骨”（单会话 `Gemini Neon High` 或 `Carbon High`）**
   - 依托 512K 上下文 + 图谱工具，第一轮**只看架构骨架与模块契约，严禁陷入具体驱动或页面细节**：
     - **PX4 必抓 4 条主干**：① 启动与调度模型（NuttX / HRT / `WorkQueue` / `ScheduledWorkItem` / `ModuleBase`）；② **uORB 消息总线**拓扑与发布/订阅频域；③ **估计与控制主链路**（Sensors → `ekf2` → `commander`/`navigator` → `mc_pos/att/rate_control` → `control_allocator` → 输出驱动）；④ 参数系统、ULog 与 Failsafe 状态机。
     - **QGC 必抓 4 条主干**：① 应用生命周期与核心管理器（`QGCApplication` / Manager 体系）；② **MAVLink 链路与协议分发**（`LinkManager` → `MultiVehicleManager` → `Vehicle` → 子协议组件）；③ **C++ ↔ QML 桥接体系**（`Fact` / `FactGroup` / `FactMetaData` / `QmlObjectListModel`）；④ 地图引擎/离线瓦片、航线任务模型（`MissionManager` / `VisualMissionItem`）与视频流管线。
   - 输出 `docs/study/00_overview.md`（含 Mermaid 架构与数据流图），写完立即 `/compact` 或重开干净会话。
3. **Step 3 — 子系统全量并行测绘（`run_workflow` 或 `/swarm`）**
   - 重点子系统（4–8 个）直接用 `/swarm`（Coordinator `Neon High` + Workers `Helium High`）；若要全仓几十个模块无遗漏覆盖，用 `run_workflow` Python 脚本扇出 `Helium (High)` 按统一模板批量解析并由 `Neon (High/XHigh)` 聚合交叉依赖表。
   - 每个子系统文档强制包含 5 项：**核心职责与入口符号**、**线程/中断/调度上下文与时序约束**、**输入输出契约**、**核心状态机与关键数据结构**、**工程借鉴与避坑评估**（明确哪些机制值得引入自有飞控/地面站，哪些属于历史包袱不要照抄）。
4. **Step 4 — 跨模块端到端“热路径”深潜 + 自有工程对标**
   - 挑选 3–5 条关键链路源码级深潜（例如：_PX4 从 IMU 中断到 DShot 输出的确定性调度_、_EKF2 传感器超时与多 IMU 切换_；_QGC 高频遥测下保持 QML 60fps 的节流与模型设计_）：
     - 全局链路追踪与底层原理推导：`Gemini Carbon (High)` 或 `Gemini Neon (XHigh)`（配合 `trace_path` 精准取样）；
     - 落到自有工程的架构对标与改造方案：切 `Claude Opus 5.5 (High)` 输出《PX4/QGC vs 自有工程架构对标与选型建议书》。
5. **Step 5 — 持久化成常驻参考知识库**
   - 将 `docs/study/` 百科文档与图谱留在本地，关键结论可同步沉淀到 `hy-memory`。后续自有工程开发需要参考时，直接 `@` 浓缩文档按需回查几行源码，彻底告别重复读百万行代码的配额浪费。

---

## 5. 可直接套用的 `agy` CLI 实战 Prompt 模板

### 模板 A：异构模型 `/swarm` 全量审计（硬件 / 软件通用）

先将当前会话切到 **`Gemini Neon (High)`**，然后运行：

```text
/swarm 对当前仓库执行只读全量审计并输出到 audit_report/ 目录。
模型分配要求：
- 所有分片审计 worker 使用 Gemini Helium (High)（注：若为飞控/电调核心控制或 ISR 目录，该 worker 使用 Gemini Neon (High)）；
- 增加 1 名 @verifier 使用 Claude Opus 5.5 (High)，只负责复核所有 P0/P1 级别问题，必须逐条回读真实源码/网表验证可触发路径，剔除误报。

拆分方式：
1. 先基于 codebase-memory-mcp（或已导出的 easyeda-agent 网表/BOM/DRC 数据）列出清晰模块边界；
2. 按子系统/维度分配独立 worker 并行检查，每条发现必须附带精确证据（file:line 或 器件位号+网络名+引脚号）、根因、影响和严重度；
3. 由 @verifier 完成红队复核后，汇总为 audit_report/SUMMARY.md，按 P0/P1/P2 排序。
```

### 模板 B：超大规模仓库（PX4 / QGC）三阶段测绘

```text
阶段 1（Neon High，单会话）：
先用 codebase-memory-mcp 对当前仓库建立/查询架构图谱，不要陷入单文件细节，梳理出顶层子系统划分、核心数据流/消息总线（uORB 或 MAVLink+Fact/QML 桥接）和启动生命周期，写入 docs/study/00_overview.md（附 Mermaid 图）。完成后暂停，等我确认重点子系统清单。

阶段 2（确认清单后，`/swarm` 或 `run_workflow`）：
针对确认的 N 个核心子系统，使用 Gemini Helium (High) 并行按统一模板生成 docs/study/<subsystem>.md（职责边界、线程/调度模型、输入输出契约、核心状态机、与我方工程的借鉴/避坑评估），最后汇总交叉依赖表。

阶段 3（切 Carbon High / Opus 5.5 High）：
基于 docs/study/ 产物，对「XXX 端到端链路」做源码级深潜，并与我方仓库 @path/to/my_repo 逐项对比，输出可落地的架构改进建议。
```

---

## 6. 长期执行的四条配额与质量铁律

1. **绝不让昂贵模型干“搜目录/看文件”的体力活**：建索引交给 `codebase-memory-mcp` / `graphify` / `easyeda-agent` / `qmllint`；大面积分片扫读交给 `Helium (High)`；把 `Neon (XHigh)` / `Carbon (High)` 留给跨模块合审与硬核逻辑；把 `Opus 5.5 (High)` 留给红队反证与架构决策。
2. **所有全量审计默认“只读先行，严禁边审边改”**：先产出带精确证据链的报告并经 `@verifier` 过滤，确认无误后再单独开会话（用 `Orchestrator: Neon High + Helium High`）按优先级分批修复。
3. **里程碑必用 `/compact` + 产物落盘**：大工程每结束一个阶段就把结构化结论写成 `.md` 落盘再压缩或重开会话，保持上下文高信噪比。
4. **善用双池配额容错**：Ultra 下 Gemini 池与 Claude 池分开计算；监控 `/usage`，如果长时间全量扫描导致某个池子接近 5 小时上限，直接让 `/swarm` 协调者把等待中的 worker 切换到另一池的模型继续跑，无需推倒重来。
