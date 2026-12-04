# Using sts_lightspeed / 编译与使用指南

[中文说明](#中文说明) · [English](#english)

---

## 中文说明

本指南涵盖从零编译、终端试玩、Python / C++ 接入，到性能基准与实机回放校验的常用命令。

### 1. 编译（CMake 3.19+ / C++17）

支持 Linux（GCC）、macOS（Clang）及 Windows（MSVC / MinGW）：

```bash
git clone --recurse-submodules https://github.com/qualcone/sts_lightspeed.git
cd sts_lightspeed
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
```

主要编译目标：

| 目标 | 说明 |
|---|---|
| `main` | 终端可交互游玩程序 |
| `test` | 基准测试与工具（随机/树搜索 Agent、动作序列回放、存档转 JSON） |
| `stscore` | C++ 静态库，供自定义程序或 RL 绑定（如 `sts1-ai`）链接 |
| `slaythespire` | 上游 Python 模块（需安装 `pybind11`） |
| `test_defect_cards` / `test_silent_cards` / `test_watcher_cards` / `test_class_relics` | 角色卡牌与遗物规则单元测试（默认不编，可用 `--target` 单独编译） |

> Release 默认开启 LTO 链接期优化；想加快编译可加 `-DSTS_LTO=OFF`。

### 2. 终端试玩

```bash
./build/main
```

按提示输入「种子、角色（`I`/`S`/`D`/`W`）、进阶等级」，例如 `LIGHTSPEED W 0`。非战斗界面可用 `print deck` / `print relics` / `print all`、`set gold 999`、`set hp 1`；战斗界面按编号选动作，药水用 `drink N` / `discard N`，`quit` 退出。

### 3. Python 模块

```bash
python3 -m pip install pybind11
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -Dpybind11_DIR=$(python3 -m pybind11 --cmakedir) -DPYTHON_EXECUTABLE=$(which python3)
cmake --build build --target slaythespire -j 8
```

```python
import slaythespire as sts

gc = sts.GameContext(sts.CharacterClass.WATCHER, sts.get_seed_long("LIGHTSPEED"), 0)
print(gc.cur_hp, gc.max_hp, gc.gold, len(gc.deck), gc.boss)

agent = sts.Agent()
agent.simulation_count_base = 200
agent.playout(gc)
print(gc.outcome, gc.floor_num)
```

> 说明：内置 `slaythespire` Python 接口为上游搜索示例（战斗由内置树搜索代理托管，且搜索会读取真 RNG）。若需无信息泄露的逐决策 RL 环境，请配合 `sts1-ai` 的 `bindings_ext/sts_env.cpp`（以 `-DSTS_FORK_LATIOS` 链接 `stscore`）使用。

### 4. C++ 静态库接入

```cmake
cmake_minimum_required(VERSION 3.19)
project(myagent LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)
add_subdirectory(sts_lightspeed EXCLUDE_FROM_ALL)
add_executable(myagent main.cpp)
target_link_libraries(myagent stscore)
```

- 战斗外状态为 `GameContext`，单场战斗状态为 `BattleContext`（`include/combat/BattleContext.h`），合法动作枚举见 `search::GameAction` 与 `search::Action`。

### 5. 基准测试与 1,765 局实机回归校验

```bash
# 单线程性能基准
./build/test simple_agent_mt 1 100000 5000
./build/test agent_mt 1 200 0 5000 120 0
```

如需用 `latioswang/sts` 的 1,765 局实机录像做回归校验（无需运行游戏本体，需安装 `zstd`）：

```bash
git clone https://github.com/latioswang/sts.git
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSTS_RESEARCH_DIR=$PWD/../sts/research
cmake --build build --target sts_bridge -j 8
cd ../sts
python3 -I research/realgame/tools/recordings.py unpack
python3 -I research/realgame/tools/run_regression.py --bridge ../sts_lightspeed/build/sts_bridge
```

---

## English

Quick guide to building, playing in the console, using the Python / C++ APIs, running benchmarks, and verifying changes against the 1,765 real-game recordings.

### 1. Build (CMake 3.19+ / C++17)

```bash
git clone --recurse-submodules https://github.com/qualcone/sts_lightspeed.git
cd sts_lightspeed
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
```

Main build targets:

| Target | What it is |
|---|---|
| `main` | Interactive console game |
| `test` | Benchmarks & tools (agent playouts, action replay, save file to JSON) |
| `stscore` | Static C++ library for custom agents / RL bindings (e.g. `sts1-ai`) |
| `slaythespire` | Upstream Python module (built when `pybind11` is configured) |
| `test_defect_cards`, `test_silent_cards`, `test_watcher_cards`, `test_class_relics` | Card & relic rule tests (build on demand via `--target`) |

Release builds enable LTO by default; pass `-DSTS_LTO=OFF` for faster incremental builds.

### 2. Play in the Console

```bash
./build/main
```

Enter a seed, character (`I`, `S`, `D`, or `W`), and ascension (e.g. `LIGHTSPEED W 0`). Outside combat: `print deck`, `print relics`, `print all`, `set gold 999`, `set hp 1`. In combat: pick options by number, use `drink N` / `discard N` for potions, or `quit` to exit.

### 3. Python Module

```bash
python3 -m pip install pybind11
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -Dpybind11_DIR=$(python3 -m pybind11 --cmakedir) -DPYTHON_EXECUTABLE=$(which python3)
cmake --build build --target slaythespire -j 8
```

```python
import slaythespire as sts

gc = sts.GameContext(sts.CharacterClass.WATCHER, sts.get_seed_long("LIGHTSPEED"), 0)
print(gc.cur_hp, gc.max_hp, gc.gold, len(gc.deck), gc.boss)

agent = sts.Agent()               # upstream's tree search agent (peeks at RNG)
agent.simulation_count_base = 200
agent.playout(gc)
print(gc.outcome, gc.floor_num)
```

For step-by-step leak-free RL environments (Ironclad & Watcher), link `stscore` via `sts1-ai`'s `bindings_ext/sts_env.cpp` with `-DSTS_FORK_LATIOS`.

### 4. C++ Static Library

```cmake
cmake_minimum_required(VERSION 3.19)
project(myagent LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)
add_subdirectory(sts_lightspeed EXCLUDE_FROM_ALL)
add_executable(myagent main.cpp)
target_link_libraries(myagent stscore)
```

`GameContext` holds the run state outside combat; `BattleContext` (`include/combat/BattleContext.h`) holds a fight; `search::GameAction` and `search::Action` enumerate and execute legal moves.

### 5. Benchmarks & 1,765-Run Real-Game Regression Test

```bash
./build/test simple_agent_mt 1 100000 5000
./build/test agent_mt 1 200 0 5000 120 0
```

To replay the 1,765 real-game recordings from [latioswang/sts](https://github.com/latioswang/sts) (no game install required; requires `zstd`):

```bash
git clone https://github.com/latioswang/sts.git
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSTS_RESEARCH_DIR=$PWD/../sts/research
cmake --build build --target sts_bridge -j 8
cd ../sts
python3 -I research/realgame/tools/recordings.py unpack
python3 -I research/realgame/tools/run_regression.py --bridge ../sts_lightspeed/build/sts_bridge
```
