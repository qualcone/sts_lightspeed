# `sts1ai` Branch Notes / 分支说明

[中文说明](#中文说明) · [English](#english)

---

## 中文说明

本仓库为面向 `sts1-ai`（铁甲战士 / 观者纯强化学习训练）独立维护的《杀戮尖塔》C++ 模拟器分支，基于 [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed)（commit `1b3b779`，上游源自 [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed)），MIT 协议开源。

### 相对 `1b3b779` 基线的改动

| 提交 / 改动 | 涉及范围 | 原因 |
|---|---|---|
| 玩家与怪物格挡上限 999（`e756825`） | `Player::gainBlock`、`Monster::addBlock`、`MonsterGainBlock` | 对齐真游戏 `AbstractCreature.addBlock` 规则（参考 `wpm216/sts_lightspeed`）。 |
| 仓库整理与双语文档 | `.gitignore`、`README.md`、`USAGE.md`、`STS1AI_BRANCH.md` | 屏蔽本地 CMake / Windows 编译产物并提供中英双语说明。 |

### 与其他社区分支的核对结论

已逐一核对 `Ethan`、`wpm216`、`jdc5549`、`merrygreek`、`luojiesi`、`langsfang`、`BoxedCoffee`、`rtsun1`、`Sunsh1neY` PR 及 issue #8：
- 上述分支中所有铁甲玩法修复（Designer In-Spire、Woman in Blue、蘑菇、发掘、血药、`Player::cc`、信使定价、烟雾弹、翻牌配对、竞技场、巫毒娃娃、红面具、缓冲、魔法花等）均已包含在 `1b3b779` 基线中。
- 刻意未引入：`wpm216` 的“每回合最多生成 50 张牌”限制（非原游戏规则，RL 环境自带步数上限）以及第三方随机数对齐 / 通信桥 / MCTS / Python 绑定层。

### `sts1-ai` 强化学习绑定集成（`STS_FORK_LATIOS`）

`sts1-ai` 的 pybind11 绑定（`bindings_ext/sts_env.cpp`）以 `-DSTS_FORK_LATIOS` 编译链接本模拟器：
- **铁甲战士与观者**：完整支持战斗、地图、奖励、商店、事件与第四幕心脏，包括观者姿态、真言、预言、保留、冥想、全知、外来影响与许愿。
- **公开信息规则**：翻牌配对（Match and Keep）仅使用已翻开信息自动结算；抽牌堆顺序对策略隐藏，仅保留公开已知牌堆顶（头槌 / 战吼 / 预言 / 冰冻之眼）。
- **安全动作掩码**：Boss 战、被包围战与单场练习战屏蔽烟雾弹；药水栏满或持有添水（Sozu）时不提供药水奖励。
- **多张自选（`GAMBLE` / `EXHAUST_MANY`）说明**：上游 `search::Action::enumerateCardSelectActions` 对赌博筹码 / 赌徒酿 / 纯洁仅枚举“选 0 张”（`MULTI_CARD_SELECT, 0`），而底层 `BattleContext::chooseGambleCards` / `chooseExhaustCards` 已完整支持任意位掩码；`sts1-ai` 绑定层通过逐张勾选 + 确认（`multi_pick`）调用该接口，避免枚举 `2^10` 组合动作。

### 协议与署名

MIT License（见 [LICENSE.md](LICENSE.md)），完整保留 `gamerpuppy/sts_lightspeed` 与 `latioswang/sts_lightspeed` 的提交历史与署名。

---

## English

Standalone maintained fork of [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed) (commit `1b3b779`, itself based on [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed)), used as the C++ game simulator for `sts1-ai` (Ironclad & Watcher RL training).

### Changes over the `1b3b779` baseline

| Commit / Change | Scope | Why |
|---|---|---|
| Cap player and monster block at 999 (`e756825`) | `Player::gainBlock`, `Monster::addBlock`, `MonsterGainBlock` | Matches `AbstractCreature.addBlock` in the real game (ported from `wpm216/sts_lightspeed`). |
| Repo hygiene & bilingual docs | `.gitignore`, `README.md`, `USAGE.md`, `STS1AI_BRANCH.md` | Ignore local CMake / Windows build artifacts and provide bilingual docs. |

### Audited against other forks

Checked against `Ethan`, `wpm216`, `jdc5549`, `merrygreek`, `luojiesi`, `langsfang`, `BoxedCoffee`, `rtsun1`, `Sunsh1neY` PRs, and issue #8:
- All Ironclad gameplay fixes from those forks (Designer In-Spire, Woman in Blue, Mushrooms, Exhume, Blood Potion, `Player::cc`, Courier prices, Smoke Bomb, Match and Keep, Colosseum, Du-Vu Doll, Red Mask, Buffer, Magic Flower, etc.) are already present in the `1b3b779` base.
- Intentionally excluded: `wpm216`'s 50-card-per-turn cap (not a real game rule; the RL env enforces its own step cap) and third-party RNG-parity / bridge / MCTS / Python-binding layers.

### RL Binding Integration (`STS_FORK_LATIOS`)

`sts1-ai`'s pybind11 binding (`bindings_ext/sts_env.cpp`) builds against this simulator with `-DSTS_FORK_LATIOS`:
- **Ironclad & Watcher**: Full combat, map, reward, shop, event, and Act 4 Heart support, including Watcher stances, Mantra, Scry, Retain, Meditate, Omniscience, Foreign Influence, and Wish.
- **Public-information rules**: Match and Keep auto-resolves using only revealed cards; draw-pile order stays hidden except publicly known top cards (Headbutt / Warcry / Scry / Frozen Eye).
- **Safe action masking**: Smoke Bomb masked in boss fights, Surrounded fights, and single-fight practice; reward potions masked when the potion belt is full or Sozu is held.
- **Multi-card selection (`GAMBLE` / `EXHAUST_MANY`) note**: Upstream `search::Action::enumerateCardSelectActions` only enumerates "pick none" (`MULTI_CARD_SELECT, 0`) for Gambling Chip / Gambler's Brew / Purity, while `BattleContext::chooseGambleCards` / `chooseExhaustCards` already execute arbitrary bitmasks; `sts1-ai`'s binding decomposes selection into sequential toggle + confirm steps (`multi_pick`) instead of enumerating `2^10` subsets.

### License & Credits

MIT ([LICENSE.md](LICENSE.md)), preserving full git history and credits from `gamerpuppy/sts_lightspeed` and `latioswang/sts_lightspeed`.
