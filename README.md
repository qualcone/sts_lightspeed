<div align="center">

# sts_lightspeed (`sts1ai` fork)

**面向大规模强化学习的高精度、高速《杀戮尖塔》C++ 模拟器分支**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)
[![C++17](https://img.shields.io/badge/C%2B%2B-17_%2B_LTO-00599C.svg)](#快速开始)
[![Verified](https://img.shields.io/badge/Real--Game_Verified-1%2C765_Runs_(0--Diff)-brightgreen)](#核心特性)
[![Speed](https://img.shields.io/badge/Speedup-1.62x--1.95x_Upstream-orange)](#核心特性)
[![RL Scale](https://img.shields.io/badge/RL_Battle--Tested-10B%2B_Steps_(0.0000_Err)-purple)](#核心特性)

[简体中文](#简体中文) · [English](#english) · [Usage / 编译与使用](USAGE.md) · [Branch Notes / 分支改动说明](STS1AI_BRANCH.md)

</div>

---

## 简体中文

本仓库是面向大规模强化学习（如观者 A20 智能体 **ScryZero** 与 `sts1-ai` 训练框架）独立维护的高精度、高速《杀戮尖塔（Slay the Spire）》C++ 模拟器分支，基于 [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed)（`1b3b779` 实机逐帧校验基线）与原版 [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) 二次开发，遵循 **MIT** 协议开源。

### 核心特性

| 维度 | 说明 |
| :--- | :--- |
| **实机逐帧校验基线** | 继承 `latioswang` 分支的 **219 项实机比对修复**，在真游戏 **1,765 局 / 754,533 步**（A0–A20：铁甲 422、静默 248、故障 249、观者 248）逐状态零差异验证，修补大量遗物、事件、随机数与结算顺序问题。 |
| **全四角色与 A20H** | 完整支持 **铁甲战士、静默猎手、故障机器人、观者**（含观者姿态、真言、预见、保留、冥想、全知、外来影响、许愿等全部机制），以及 A20 第三幕双 Boss 与第四幕矛盾/腐化之心。 |
| **极致性能** | 紧凑动作队列、扁平状态表、内联牌堆、单趟合法性扫描与 LTO，较原版提速 **1.62x–1.95x**；配合多进程异步 RL 训练在单卡可达 **8,000–13,000 steps/s**。 |
| **百亿步实战压测** | 已在纯 RL 训练中完成累计 **100 亿+ 步、数千万局**（覆盖 A0–A20H 完整局、残局续打与单场专项练习）高压运行验证，模拟器运行错误率 **`0.0000`**。 |

### 本分支核心改动

#### 1. 模拟器内核修复与工程化（本仓库）
- **999 格挡上限（`e756825`）**：在 `Player::gainBlock`、`Monster::addBlock`、`MonsterGainBlock` 补齐 999 格挡封顶，对齐原版 `AbstractCreature.addBlock`。
- **蓝宝石钥匙清理顺序修复（`17d662c`）**：在 `GameAction.cpp` 中压缩遗物奖励数组前先判定并清除 `sapphireKey`，修复拿取绑定蓝宝石钥匙的遗物后钥匙残留问题。
- **快照拷贝回调安全修复（`a1c799a`）**：将 `GameContext.cpp` 切幕与设计师事件中的 `regainControlAction` 改为无捕获 lambda（`[]` 访问 `gc.act` / `gc.miscRng`），彻底消除 `GameContext` 拷贝后 `[=]` 隐式捕获 `this` 导致的悬空指针风险。
- **社区分支全面核对**：逐一审计 `Ethan`、`wpm216`、`jdc5549`、`merrygreek`、`luojiesi`、`langsfang`、`BoxedCoffee`、`rtsun1`、`Sunsh1neY` PR 及 issue #8，确认全部核心玩法修复已合入，详见 [STS1AI_BRANCH.md](STS1AI_BRANCH.md)。
- **跨平台构建**：支持 CMake 4、Windows MSVC 与 Linux GCC 双平台编译及 LTO 优化。

#### 2. RL 绑定层与自动化验证生态（配套 `sts1-ai` / `ScryZero`）
在保持本模拟器内核干净的前提下，上层 RL 绑定与验证套件围绕本内核构建了：
- **多选操作与高压练习支持**：支持 `GAMBLE` / `EXHAUST_MANY` 逐张勾选确认（`multi_pick`）、A20 真三幕双 Boss 跨幕连打、三钥匙第四幕残局续打与跨幕合成冷启动练习。
- **严格零泄露公开信息边界**：动作预演副本重洗隐藏抽牌堆杜绝牌序泄露；持有符文圆顶（Runic Dome）自动屏蔽意图与回合结束预演；翻牌配对（Match and Keep）仅基于已翻开信息决策。
- **全套自动化回归与实机桥接**：包含 `leak_test` / `known_top_test`（零泄露校验）、`event_stress` / `watcher_stress`（规则与全事件压测）、`replay_test` / `hang_replay`（确定性重放与卡死取证），并支持通过 CommunicationMod 与正版客户端实时比对及联动。

### 快速开始

```bash
git clone --recurse-submodules https://github.com/qualcone/sts_lightspeed.git
cd sts_lightspeed
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
printf 'LIGHTSPEED W 0\n' | ./build/main | head
```

> 更多编译选项（Python 绑定、C++ 静态库集成、性能基准）请查看 [USAGE.md](USAGE.md)。

### 致谢与协议

- **协议**：采用 **MIT License**（详见 [LICENSE.md](LICENSE.md)），完整保留上游提交历史与作者署名。
- **致谢**：基于 [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) 与 [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed) 构建；部分角色移植与修复参考了 `Attemory`、`hewzhew/SpireSim`、`klottick/spire-gym`、`jdc5549`、`wpm216`（均为 MIT）。
- 《杀戮尖塔》（Slay the Spire）版权归 Mega Crit 所有；本项目与官方无隶属关系，不包含任何游戏反编译代码或游戏资源文件。

---

## English

A fast, high-fidelity C++ Slay the Spire simulator fork maintained for large-scale RL training (powering **ScryZero** and `sts1-ai`), built on [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed) (`1b3b779`) and upstream [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) under the **MIT** license.

### Highlights

| Dimension | Details |
| :--- | :--- |
| **Real-Game Verified Baseline** | Inherits **219 fixes** verified with zero state diffs across **1,765 real-game runs / 754,533 moves** (Ascensions 0–20: Ironclad 422, Silent 248, Defect 249, Watcher 248). |
| **All Four Characters & A20H** | Full support for Ironclad, Silent, Defect, and Watcher (stances, Mantra, Scry, Retain, Meditate, Omniscience, Foreign Influence, Wish, etc.), plus A20 Act 3 double-boss and Act 4 Shield & Spear / Corrupt Heart. |
| **High Throughput** | Compact action queue, flat status tables, inline card piles, single-pass legality masks, and LTO (**1.62x–1.95x** faster than upstream; **8k–13k env steps/s** in single-GPU RL training). |
| **10B+ Step Battle-Testing** | Validated across **10B+ RL training steps and tens of millions of games** (full A0–A20H runs, rest-of-run practice, and single-fight practice) with **`0.0000`** simulator error rate. |

### Fork Additions

#### 1. Core Simulator Fixes & Engineering (this repo)
- **999 Block Cap (`e756825`)**: Caps player and monster block at 999 in `Player::gainBlock`, `Monster::addBlock`, and `MonsterGainBlock`, matching `AbstractCreature.addBlock`.
- **Sapphire Key Compaction Fix (`17d662c`)**: Checks and clears `sapphireKey` before compacting the relic rewards array in `GameAction.cpp`.
- **Copy-Safe `regainControlAction` Callbacks (`a1c799a`)**: Replaces `[=]` lambdas capturing `this` in `GameContext.cpp` with captureless `[]` lambdas reading `gc.act` / `gc.miscRng`, preventing dangling-`this` UB when copying `GameContext` snapshots.
- **Community Fork Audit**: Audited against `Ethan`, `wpm216`, `jdc5549`, `merrygreek`, `luojiesi`, `langsfang`, `BoxedCoffee`, `rtsun1`, `Sunsh1neY` PRs, and issue #8 (see [STS1AI_BRANCH.md](STS1AI_BRANCH.md)).
- **Cross-Platform Build**: CMake 4 compatibility with Windows MSVC / Linux GCC builds and LTO.

#### 2. RL Binding & Verification Ecosystem (`sts1-ai` / `ScryZero`)
Built cleanly on top of this core without polluting simulator internals:
- **Multi-Card Selection & Practice Modes**: Sequential toggle-and-confirm support for `GAMBLE` / `EXHAUST_MANY` (`multi_pick`), true Act 3 double-boss chaining, keyed Act 4 rest-of-run practice, and synthetic cold-start practice.
- **Strict Public-Information Boundary**: Scratch action previews reshuffle hidden draw-pile cards with throwaway seeds (zero deck-order leaks); Runic Dome hides intents and end-of-turn previews; Match and Keep uses only revealed cards.
- **Automated Regression & Live Bridge**: Zero-leak tests (`leak_test`, `known_top_test`), character/event stress tests (`event_stress`, `watcher_stress`), deterministic replay/forensics (`replay_test`, `hang_replay`), and CommunicationMod live-game bridging.

### Known Upstream Limitations

- Non-deterministic real-game RNG (Discovery frame-rate RNG, Courier unseeded replacement card, end-of-turn exhaust shuffle order, Secret Portal 800s timer) cannot be reproduced from seed alone.
- Stance state is not exposed by CommunicationMod and was verified indirectly via damage, energy, and intents.
- A potion reward with a full belt is dropped by the simulator (handled via safe masking in the RL binding).

### Quick Start

```bash
git clone --recurse-submodules https://github.com/qualcone/sts_lightspeed.git
cd sts_lightspeed
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
printf 'LIGHTSPEED W 0\n' | ./build/main | head
```

Builds the console simulator (`main`), benchmarks/tools (`test`), and static C++ library. See [USAGE.md](USAGE.md) for Python bindings and library integration.

### Credits & License

- **License**: MIT ([LICENSE.md](LICENSE.md)), preserving full upstream git history.
- **Credits**: Built on [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) and [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed), with character ports and fixes referencing `Attemory/sts_lightspeed`, `hewzhew/SpireSim`, `klottick/spire-gym`, `jdc5549/sts_lightspeed`, and `wpm216/sts_lightspeed` (all MIT).
- Slay the Spire is made by Mega Crit. This project is unaffiliated with Mega Crit and contains no decompiled game code or game assets.
