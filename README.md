# sts_lightspeed (`sts1ai` fork)

[中文说明](#中文说明) · [English](#english) · [Usage / 编译与使用](USAGE.md) · [Branch Notes / 分支改动说明](STS1AI_BRANCH.md)

---

## 中文说明

面向强化学习训练（`sts1-ai`）独立维护的高精度、高速《杀戮尖塔》C++ 模拟器分支，基于 [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed)（`1b3b779`，实机逐帧比对校验版）与原版 [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) 二次开发，采用 MIT 协议开源。

### 核心特性

| 维度 | 说明 |
|---|---|
| **高还原度基线** | 继承 `latioswang` 分支的 **219 项实机校验修复**（在真游戏 1,765 局 / 75.4 万步全进阶 0–20 回放中逐状态比对验证），修补了原版大量遗物、事件、AI 随机数与结算顺序问题。 |
| **全角色支持** | 完整支持 **铁甲战士、静默猎手、故障机器人、观者** 四角色（含观者姿态、真言、预言、保留、冥想、全知、外来影响、许愿等全部机制）。 |
| **高性能** | 优化动作队列、扁平状态表、内联牌堆与无分支合法性掩码，开启 LTO 后相比原版提速 **1.6x–1.95x**。 |
| **`sts1ai` 分支改动** | 补齐玩家/怪物 **999 格挡上限**（对齐原版 `AbstractCreature.addBlock`）；适配 `sts1-ai` 的 `STS_FORK_LATIOS` pybind11 绑定（公开信息规则、烟雾弹/满药水栏安全掩码、铁甲与观者纯 RL 训练）；详见 [STS1AI_BRANCH.md](STS1AI_BRANCH.md)。 |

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

A standalone maintained fork of the fast, high-fidelity C++ Slay the Spire simulator for RL training (`sts1-ai`), built on top of [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed) (`1b3b779`) and upstream [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed) under the MIT license.

### Highlights

| Measure | Details |
|---|---|
| **Real-game verified baseline** | Inherits **219 fixes** verified against 1,765 real-game runs (754,533 moves across ascensions 0–20) with full state comparison after every move (Ironclad 422, Silent 248, Defect 249, Watcher 248 zero-diff runs). |
| **All four characters** | Supports Ironclad, Silent, Defect, and Watcher (including stances, Mantra, Scry, Retain, Meditate, Omniscience, Foreign Influence, and Wish). |
| **Speed** | Compact action queue, flat player status tables, inline card piles, branch-free legality masks, and LTO (**1.62x–1.95x** upstream on tree search benchmarks). |
| **`sts1ai` fork additions** | Caps player and monster block at **999** (matching `AbstractCreature.addBlock`); targets `sts1-ai`'s `STS_FORK_LATIOS` pybind11 RL bindings for Ironclad & Watcher. See [STS1AI_BRANCH.md](STS1AI_BRANCH.md) for the full list. |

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
