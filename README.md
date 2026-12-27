# sts_lightspeed (`sts1ai` fork)

[中文说明](#中文说明) · [English](#english) · [Usage / 编译与使用](USAGE.md) · [Branch Notes / 分支改动说明](STS1AI_BRANCH.md)

---

## 中文说明

面向大规模强化学习训练（`sts1-ai`）独立维护的高精度、高速《杀戮尖塔》C++ 模拟器分支，基于 [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed)（`1b3b779`，实机逐帧比对校验版）与原版 [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) 二次开发，采用 MIT 协议开源。

### 核心特性

| 维度 | 说明 |
|---|---|
| **高还原度基线** | 继承 `latioswang` 分支的 **219 项实机校验修复**（在真游戏 1,765 局 / 754,533 步全进阶 0–20 回放中逐状态零差异比对验证：铁甲 422 局、静默 248 局、故障 249 局、观者 248 局），修补了原版大量遗物、事件、AI 随机数与结算顺序问题。 |
| **全角色支持** | 完整支持 **铁甲战士、静默猎手、故障机器人、观者** 四角色（含观者姿态、真言、预言、保留、冥想、全知、外来影响、许愿等全部机制）以及 A20 三幕双 Boss 与第四幕矛盾/心脏。 |
| **高性能** | 紧凑动作队列、扁平状态表、内联牌堆、单趟合法性扫描与 LTO，相比原版提速 **1.62x–1.95x**；配合 `sts1-ai` 异步多进程训练可在单卡达到 **8,000–13,000 步/秒**。 |
| **超大规模实战压测** | 已在 `sts1-ai` 纯 RL 训练中完成累计 **100 亿+ 步、数千万局**（铁甲战士 v9/v10 及观者，覆盖 A0–A20H 完整局、残局续打与单场练习）高压运行验证，运行错误率 `0.0000`。 |

### `sts1ai` 分支改动与深度适配

#### 1. 模拟器核心改动（本仓库）
- **999 格挡上限（`e756825`）**：在 `Player::gainBlock`、`Monster::addBlock`、`MonsterGainBlock` 补齐 999 格挡封顶，对齐原版 `AbstractCreature.addBlock`。
- **蓝宝石钥匙清理顺序修复（`17d662c`）**：在 `GameAction.cpp` 中压缩遗物奖励数组前先判定并清除 `sapphireKey`，修复拿取绑定蓝宝石钥匙的遗物后钥匙残留的问题。
- **快照拷贝回调安全修复（`GameContext.cpp`）**：将切幕与设计师事件中的 `regainControlAction` 改为无捕获 lambda（`[]` 访问参数 `gc.act` / `gc.miscRng`），消除 `GameContext` 拷贝后 `[=]` 隐式捕获 `this` 导致的悬空指针风险。
- **社区分支全面核对**：逐一比对 `Ethan`、`wpm216`、`jdc5549`、`merrygreek`、`luojiesi`、`langsfang`、`BoxedCoffee`、`rtsun1`、`Sunsh1neY` PR 及 issue #8，确认全部铁甲玩法修复已包含在 `1b3b779` 基线中，并明确记录刻意排除项（详见 [STS1AI_BRANCH.md](STS1AI_BRANCH.md)）。
- **构建与工程化**：适配 CMake 4、Windows MSVC / Linux GCC 双平台编译、LTO 优化与双语文档。

#### 2. RL 绑定层与环境集成（`sts1-ai/bindings_ext/sts_env.cpp`，`-DSTS_FORK_LATIOS`）
在保持本模拟器内核干净的前提下，`sts1-ai` 绑定层针对 RL 训练完成了大量边界补齐与绕坑：
- **多张自选完整支持（`GAMBLE` / `EXHAUST_MANY`）**：绕过上游 `search::Action::enumerateCardSelectActions` 对赌博筹码、赌徒酿、纯洁只枚举“选 0 张”的存根，改为逐张勾选 + 确认（`multi_pick`）直接调用底层 `chooseGambleCards` / `chooseExhaustCards`。
- **A20 真双 Boss 与第四幕心脏练习**：支持 `resetPractice` 跨幕/三幕双 Boss 连打（经 `afterBattle()` 进入 51 层保留遗物与药水）、`giveKeys` 三钥匙第四幕残局续打（`ror_act4`）及跨幕合成冷启动练习（`resetSyntheticPractice`）。
- **严格公开信息边界与无泄露预演**：
  - 动作预演副本（`computePreviews`）对隐藏抽牌堆做确定性抛弃种子重洗，杜绝浩劫及抽牌触发牌泄露隐藏牌序；
  - 持有符文圆顶（Runic Dome）时自动隐藏敌人意图与回合结束预演；
  - 翻牌配对（Match and Keep）仅基于已翻开信息自动结算；
  - 修复非 Designer In-Spire 事件读取未初始化事件字段污染观测的问题。
- **安全动作掩码**：Boss 战、被包围战与单场练习屏蔽烟雾弹；药水栏满或持有添水（Sozu）时屏蔽药水奖励；单场练习清零残余涅奥的哀恸层数。

### 测试与验证体系

除上游自带的 `1,765` 局实机逐帧比对基线外，在 `sts1-ai` 中建立了完整的自动化回归与确定性校验套件：
- **信息泄露与公开信息回归**：`leak_test.py`（重洗真实抽牌堆隐藏部分，验证数十万步观测逐位一致）、`known_top_test.py`（头槌/战吼/预言/冰冻之眼公开牌堆顶校验）。
- **规则与边界压力测试**：`event_stress.py`（全事件分支压测）、`watcher_stress.py` / `watcher_review_test.py` / `stance_exit_test.py`（观者姿态/预言/保留/冥想/全知/许愿专项回归）、`potion_reward_test.py`（满药水栏与添水边界）。
- **确定性重放与卡死取证**：`replay_test.py` / `snapbank_test.py` / `run_practice_test.py`（跨进程快照与两段式第四幕重放校验）、`hang_replay.py`（看门狗卡死轨迹确定性复现）、`iron_fingerprint.py`（构建一致性指纹）。
- **实机联调与通信桥**：`bindings_ext/realgame/` 支持通过 CommunicationMod 与真游戏客户端进行状态比对与实机对战接入。

### 快速开始

```bash
git clone --recurse-submodules https://github.com/qualcone/sts_lightspeed.git
cd sts_lightspeed
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
printf 'LIGHTSPEED W 0\n' | ./build/main | head
```

> 更多编译选项（Python 绑定、C++ 库接入、性能测试）见 [USAGE.md](USAGE.md)。

### 致谢与协议

- 本项目遵循 **MIT License**（见 [LICENSE.md](LICENSE.md)），完整保留上游提交历史与署名。
- 底层模拟器原作者：[gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed)；高精度实机校验与性能优化基线：[latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed)；其他角色与修复参考自 `Attemory`、`hewzhew/SpireSim`、`klottick/spire-gym`、`jdc5549`、`wpm216`（均为 MIT）。
- 《杀戮尖塔》（Slay the Spire）由 Mega Crit 制作，本项目与官方无隶属关系，不包含任何游戏反编译代码或游戏资源文件。

---

## English

A standalone maintained fork of the fast, high-fidelity C++ Slay the Spire simulator for large-scale RL training (`sts1-ai`), built on top of [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed) (`1b3b779`) and upstream [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) under the MIT license.

### Highlights

| Measure | Details |
|---|---|
| **Real-game verified baseline** | Inherits **219 fixes** verified against 1,765 real-game runs (754,533 moves across ascensions 0–20) with full state comparison after every move (Ironclad 422, Silent 248, Defect 249, Watcher 248 zero-diff runs). |
| **All four characters** | Supports Ironclad, Silent, Defect, and Watcher (including stances, Mantra, Scry, Retain, Meditate, Omniscience, Foreign Influence, and Wish), plus A20 Act 3 double-boss and Act 4 Shield & Spear / Corrupt Heart. |
| **Speed** | Compact action queue, flat player status tables, inline card piles, single-pass legality masks, and LTO (**1.62x–1.95x** upstream on tree search benchmarks; **8k–13k env steps/s** in `sts1-ai` single-GPU RL training). |
| **RL-scale battle testing** | Battle-tested across **10B+ RL training steps and tens of millions of games** (Ironclad v9/v10 & Watcher across A0–A20H full runs, rest-of-run practice, and single-fight practice) with `0.0000` simulator error rate. |

### `sts1ai` Fork Additions & RL Integration

#### 1. Core Simulator Changes (this repo)
- **999 Block Cap (`e756825`)**: Caps player and monster block at 999 in `Player::gainBlock`, `Monster::addBlock`, and `MonsterGainBlock`, matching `AbstractCreature.addBlock` in the real game.
- **Sapphire Key Compaction Fix (`17d662c`)**: Checks and clears `sapphireKey` before compacting the relic rewards array in `GameAction.cpp`.
- **Copy-Safe `regainControlAction` Callbacks (`GameContext.cpp`)**: Replaces `[=]` lambdas capturing `this` with captureless `[]` lambdas reading `gc.act` / `gc.miscRng`, preventing dangling-`this` UB when copying `GameContext` snapshots.
- **Community Fork Audit**: Audited against `Ethan`, `wpm216`, `jdc5549`, `merrygreek`, `luojiesi`, `langsfang`, `BoxedCoffee`, `rtsun1`, `Sunsh1neY` PRs, and issue #8; all Ironclad gameplay fixes are confirmed present in `1b3b779` (see [STS1AI_BRANCH.md](STS1AI_BRANCH.md)).
- **Build & Tooling**: CMake 4 compatibility, cross-platform Windows MSVC / Linux GCC builds with LTO, and bilingual documentation.

#### 2. RL Binding Integration (`sts1-ai/bindings_ext/sts_env.cpp`, `-DSTS_FORK_LATIOS`)
- **Full Multi-Card Selection (`GAMBLE` / `EXHAUST_MANY`)**: Bypasses upstream `search::Action::enumerateCardSelectActions`'s "pick none" stub for Gambling Chip, Gambler's Brew, and Purity via sequential toggle + confirm (`multi_pick`) calling `chooseGambleCards` / `chooseExhaustCards` directly.
- **A20 Double-Boss & Act 4 Heart Practice**: True Act 3 double-boss practice (`afterBattle()` into floor 51 preserving relics/potions), keyed Act 4 rest-of-run practice (`giveKeys`), and synthetic cold-start practice (`resetSyntheticPractice`).
- **Strict Public-Information Boundary**: Scratch action previews (`computePreviews`) reshuffle hidden draw-pile cards with deterministic throwaway seeds (preventing Havoc/draw-trigger order leaks); Runic Dome hides intents and end-of-turn previews; Match and Keep auto-resolves using only revealed cards; uninitialized Designer In-Spire fields are masked off on other events.
- **Safe Action Masking**: Smoke Bomb masked in boss fights, Surrounded fights, and single-fight practice; reward potions masked when belt is full or Sozu is held; leftover Neow's Lament charges cleared in single-fight practice.

### Testing & Verification Suite

Beyond the inherited 1,765 real-game zero-diff replay baseline, `sts1-ai` runs an automated regression suite against this simulator:
- **Zero-Leak & Public-Info Tests**: `leak_test.py` (reshuffles hidden draw pile across hundreds of thousands of steps, asserting bit-identical observations), `known_top_test.py` (Headbutt / Warcry / Scry / Frozen Eye top-of-deck verification).
- **Gameplay & Edge-Case Stress Tests**: `event_stress.py`, `watcher_stress.py`, `watcher_review_test.py`, `stance_exit_test.py`, `potion_reward_test.py`.
- **Deterministic Replay & Forensics**: `replay_test.py`, `snapbank_test.py`, `run_practice_test.py` (including two-stage Act 4 snapshot replays), `hang_replay.py` (deterministic watchdog timeout reproduction), and `iron_fingerprint.py`.
- **Live Game Bridge**: `bindings_ext/realgame/` supports CommunicationMod state comparison and live-game play against the real Slay the Spire client.

### Known Upstream Differences & Limitations

- Non-deterministic real-game randomness (Discovery frame-rate RNG, Courier unseeded replacement card, end-of-turn exhaust shuffle order, Secret Portal 800s timer) cannot be reproduced from seed alone.
- Stance state is not exposed by Communication Mod and was verified indirectly via damage, energy, and intents.
- A potion reward with a full belt is dropped by the simulator (handled via safe masking in `sts1-ai`'s RL binding).

### Quick Start

```bash
git clone --recurse-submodules https://github.com/qualcone/sts_lightspeed.git
cd sts_lightspeed
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
printf 'LIGHTSPEED W 0\n' | ./build/main | head
```

This builds the console simulator (`main`), benchmarks/tools (`test`), and the static C++ library. See [USAGE.md](USAGE.md) for Python bindings and C++ library usage.

### Credits & License

- **License**: MIT ([LICENSE.md](LICENSE.md)), preserving full git history from upstream.
- **Credits**: Built on [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) and [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed). Character ports and fixes reference `Attemory/sts_lightspeed`, `hewzhew/SpireSim`, `klottick/spire-gym`, `jdc5549/sts_lightspeed`, and `wpm216/sts_lightspeed` (all MIT).
- Slay the Spire is made by Mega Crit. This project is unaffiliated with Mega Crit and contains no decompiled game code or game assets.
