# Local branch `sts1ai-latios` (sts1-ai project, not pushed)

Base: latioswang/sts_lightspeed `master` @ 1b3b779 (2026-11-10). That fork was checked move by move against the
real game (1,765 recorded runs, 422 Ironclad runs with no difference, 219 fixes) and has all four characters.

Our commits on top, one fix each:

| Commit | What | Why |
|---|---|---|
| Cap player and monster block at 999 | `Player::gainBlock`, `Monster::addBlock`, `MonsterGainBlock` | the game's `AbstractCreature.addBlock` caps at 999; from wpm216/sts_lightspeed |

Checked against the other forks of gamerpuppy/sts_lightspeed (Ethan, wpm216, jdc5549, merrygreek, luojiesi,
langsfang, BoxedCoffee, rtsun1, Sunsh1neY PRs, issue #8): everything else they fix for Ironclad play is already in
this base (Designer, Woman in Blue, Mushrooms, Exhume, Blood Potion, Player::cc, Courier prices, Smoke Bomb,
Match and Keep, Colosseum, Du-Vu Doll, Red Mask, Buffer, Magic Flower, ...). Not taken on purpose:
- wpm216's 50-card cap on cards made per turn (Corruption + Dead Branch): not a game rule; the env has a step limit.
- RNG-parity / bridge / MCTS / Python-binding commits of the other forks (we do not use their bindings).

The env binding (`bindings_ext`) adds for this fork (`STS_FORK_LATIOS`): Match and Keep resolved with public
information only, Smoke Bomb masked in boss fights / while Surrounded / in single practice fights, reward potions
not offered with a full belt or Sozu.
