# PGMacD WorldGen

A Minecraft worldgen mod that puts **destinations** into worlds.

Rare, composed settlements you can spend an afternoon in, and colossal procedurally-generated
landmarks you can see from a thousand blocks away. Not a terrain generator, not a difficulty mod.
It doesn't change how the game plays; it adds places worth travelling to.

> **Status: design complete, implementation not started.** There is no code in this repository yet.

## The idea

Most procedural worlds are varied in ways that stop mattering after the third world. The randomness
that keeps mattering is **what has been built in a world and where**.

So: a site is never a single structure. It is 15 to 40 buildings with streets between them, a
boundary, a centre, terrain blended underneath, and loot distributed by what each building is. A
lone pristine building in a forest reads as someone cheating; a walled town reads as a place.

And sites are **rare**. Roughly 95% untouched wilderness, 5% spectacle, the same shape as woodland
mansions and ancient cities. You keep a normal survival world *and* get somewhere to go. Density is
fully configurable per dimension if you want a denser world.

## Planned targets

Forge **1.20.1** plus NeoForge **1.21.1, 1.21.8, 1.21.9, 1.21.10, 1.21.11, 26.1, 26.2**.

Requires [MC3DPrint](https://mc3dprint.dev). Works alongside RFTools Dimensions but never requires
it.

## Documentation

| Document | What it covers |
|---|---|
| [`docs/START-HERE.md`](docs/START-HERE.md) | Entry point for anyone picking this up |
| [`docs/DESIGN.html`](docs/DESIGN.html) | The design: goals, non-goals, and why it is shaped this way |
| [`docs/decisions.md`](docs/decisions.md) | Settled decisions with reasoning and rejected alternatives |
| [`docs/work-plan.md`](docs/work-plan.md) | Build order and acceptance criteria |
| [`docs/references/yung-worldgen.md`](docs/references/yung-worldgen.md) | Lessons from reading YUNG's worldgen mods, with pinned commits |

## License

MIT. See [LICENSE](LICENSE).

Worldgen research draws on reading the source of [YUNG's mods](https://github.com/YUNG-GANG)
(MIT) and [RFTools Dimensions](https://github.com/McJtyMods/RFToolsDimensions) (MIT). No code from
either is vendored here; `docs/references/` records findings with pinned commit SHAs so they can be
re-verified against the original sources.
