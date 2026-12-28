# Stats

Attributes such as speed, armor and max health: a base value and the modifiers on it, from items, effects or anything else. Part of the combat set (`tags`, `stats`, `effects`, `health`).

- Version 0.2.1, engine 0.9, no required modules
- State: `stats::Stats` (16 `Stat`: `base`, `value`, `min`, `max`)
- Simulation: `sim/Stats.h`

## In the editor

[Modules] > stats > **Demo**, once the project's game code is built. One attack value and six modifiers to switch on, with the value after each step of the evaluation order. The window ends with the code a game needs for it.

![The stats demo](images/demo.png)

## Evaluation order

Whatever order modifiers are listed in:

1. `Add`: flat values are summed and added to the base
2. `PercentAdd`: percents are summed and applied once (`+100` and `+200` = +30%)
3. `Multiply`: each factor is applied in turn (64-bit intermediates, division truncates toward zero)
4. `Override`: the last one in list order replaces the result

Then the value is clamped to `[min, max]`. All values are **fixed-point integers, 1000 = 1.0**, so results are bit-identical on every platform.

## Designer surface

Registers no system: it is the arithmetic under `effects`, which has the designer's side (changes to speed, maximum health and damage taken, their amounts and durations). Use `effects` in `game.compose`; `tools/kit.ps1 add combat` adds both.

| | |
|---|---|
| Attaches to | nothing by itself (`game.compose` can't `use` it); `effects` uses it on the kinds it is on |
| Numbers | none |
| Rows | none |
| Scene objects | none |
| Events | none |
| Actions | none |
| UI bindings | none |
| Rule conditions and effects | none |

## Adding

```
tools\module.ps1 add -Project <your project> stats
```

```cpp
// source/sim/World.h
MEALKIT_FIELD(stats::Stats, stats, {}, "Stats");

stats::define(pawn.stats, kSpeed, stats::fromWhole(7), 0, stats::fromWhole(20));
const stats::Modifier mods[] = {stats::mod(kSpeed, stats::ModOp::PercentAdd, 250)};
stats::recompute(pawn.stats, mods, 1);
float speed = stats::toFloat(stats::value(pawn.stats, kSpeed)); // convert only on the view side
```

Normally the `effects` module collects the modifiers for you.

## Reference

| Function | What it does |
|---|---|
| `define(stats, index, base, min, max)` | Sets base and range |
| `mod(stat, op, amount)` | Builds a `Modifier` (reflected structs aren't aggregates) |
| `recompute(stats, mods, n)` | Recomputes every value |
| `value(stats, index)`, `fromWhole(n)`, `toFloat(v)` | Reading and conversion |

## Version history

- 0.2.1: short summary, features, Korean text, cover and demo clip for the registry site
- 0.2.0: demo in the editor (`editor/`)
