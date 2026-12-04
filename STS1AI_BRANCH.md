# `sts1ai` (`sts_lightspeed` fork for `sts1-ai`)

Standalone maintained fork of [latioswang/sts_lightspeed](https://github.com/latioswang/sts_lightspeed) (commit `1b3b779`, itself based on [gamerpuppy/sts_lightspeed](https://github.com/gamerpuppy/sts_lightspeed)), used as the C++ game simulator for `sts1-ai` (Ironclad & Watcher RL training).

## Changes over the `1b3b779` baseline

| Commit / Change | Scope | Why |
|---|---|---|
| Cap player and monster block at 999 (`e756825`) | `Player::gainBlock`, `Monster::addBlock`, `MonsterGainBlock` | Matches `AbstractCreature.addBlock` in the real game (ported from `wpm216/sts_lightspeed`). |
| Repo hygiene & notes | `.gitignore`, `STS1AI_BRANCH.md` | Ignore local CMake / Windows build artifacts and document the fork. |

### Audited against other forks

Checked against `Ethan`, `wpm216`, `jdc5549`, `merrygreek`, `luojiesi`, `langsfang`, `BoxedCoffee`, `rtsun1`, `Sunsh1neY` PRs, and issue #8:
- All Ironclad gameplay fixes from those forks (Designer In-Spire, Woman in Blue, Mushrooms, Exhume, Blood Potion, `Player::cc`, Courier prices, Smoke Bomb, Match and Keep, Colosseum, Du-Vu Doll, Red Mask, Buffer, Magic Flower, etc.) are already present in the `1b3b779` base.
- Intentionally excluded: `wpm216`'s 50-card-per-turn cap (not a real game rule; the RL env enforces its own step cap) and third-party RNG-parity / bridge / MCTS / Python-binding layers.

## RL Binding Integration (`STS_FORK_LATIOS`)

`sts1-ai`'s pybind11 binding (`bindings_ext/sts_env.cpp`) builds against this simulator with `-DSTS_FORK_LATIOS`:
- **Ironclad & Watcher**: Full combat, map, reward, shop, event, and Act 4 Heart support, including Watcher stances, Mantra, Scry, Retain, Meditate, Omniscience, Foreign Influence, and Wish.
- **Public-information rules**: Match and Keep auto-resolves using only revealed cards; draw-pile order stays hidden except publicly known top cards (Headbutt / Warcry / Scry / Frozen Eye).
- **Safe action masking**: Smoke Bomb masked in boss fights, Surrounded fights, and single-fight practice; reward potions masked when the potion belt is full or Sozu is held.

## License & Credits

MIT ([LICENSE.md](LICENSE.md)), preserving full git history and credits from `gamerpuppy/sts_lightspeed` and `latioswang/sts_lightspeed`.
