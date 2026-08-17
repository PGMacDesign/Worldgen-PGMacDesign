# Start here

You are picking up a Minecraft mod that has been fully designed and researched but **not yet
built**. No code exists. This document is the entry point.

## What we are building

A standalone Minecraft worldgen mod that puts **destinations** into worlds: rare, composed
settlements and procedurally synthesized megastructures. Not a terrain generator, not a difficulty
mod, not an RFTools addon.

| | |
|---|---|
| Mod id | `pgmacd_worldgen` |
| Display name | `PGMacD WorldGen` |
| Repo | `PGMacDesign/Worldgen-PGMacDesign` |
| License | MIT |
| Targets | Forge **1.20.1** (Java 17) plus NeoForge **1.21.1, 1.21.8, 1.21.9, 1.21.10, 1.21.11, 26.1, 26.2**. Eight in total. |
| Hard dependency | MC3DPrint (required in v1, relaxed later) |
| Never a dependency | RFTools Dimensions, in either direction |

## Read in this order

1. **`DESIGN.html`** (this directory, open in a browser). What the mod is, why it is shaped this
   way, goals and explicit non-goals. Start at the top; it is written to be read straight through.
2. **`decisions.md`**. Every settled decision with its reasoning. **Do not re-litigate anything in
   this file.** If you think one is wrong, say so and stop rather than quietly building something
   else.
3. **`work-plan.md`**. The build order, every ticket, and acceptance criteria. This mirrors Linear.
4. **`references/yung-worldgen.md`**. Extracted lessons from reading YUNG's worldgen mods, which
   solve several of the problems this project faces. Consult when you reach the relevant subsystem;
   no need to read it cover to cover up front.

## Where the work is tracked

Linear project **Worldgen-PGMacDesign**, team `PGM`, tickets **PGM-184** through **PGM-203**:
<https://linear.app/pgmacdesign/project/worldgen-pgmacdesign-aa1ac6988c20>

`work-plan.md` is a full mirror, so **you can work entirely from this repo if Linear is
unavailable.** When both exist, Linear is the live status and this repo is the reasoning.

## How to work

- The user kicks off with the **`gated-build`** skill and stays available. **Ask questions when you
  need them.** This is not a fully autonomous run.
- Full git cycle after code changes: commit, push, PR.
- **Every feature ships on all eight targets.** "It works on 1.21.1" is a half-done feature.
  Retrofitting version parity later is far more expensive than doing it as you go.
- Public repo hygiene: no secrets, no personal information, no Linear ticket ids in committed
  files. Ticket ids belong in branch names, commit messages, and PR descriptions.

## Start with M1, not M0

The first milestone in Linear is **M0 Validation**, three spikes. Two of them **cannot be completed
by an agent alone**:

- **PGM-184** asks whether synthesized megastructures look good. Its entire output is a human visual
  judgement.
- **PGM-185** needs a running Minecraft with RFTools Dimensions installed.

The user's decision: **build first, then look.** So begin at **M1 Foundations (PGM-187)**, which is
agent-completable end to end, and run the spikes when there is something worth looking at.

Keep PGM-184's technique list in view while building the synthesizer; it is the distilled version of
what makes procedural geometry look intentional rather than generated.

## The one constraint that shapes everything

**Minecraft caps structures at a 128-block radius.** A chunk scans only 8 chunks out when
collecting structure references, so pieces further than 128 blocks from the start are silently never
placed. Terrain adaptation spends from the same budget.

**A site is therefore capped at ~232 blocks across.** This is verified at bytecode level on 1.20.1
and in decompiled source on 1.21.1. It is not negotiable, and scale beyond one site comes from
region layout, where a dense core is a *cluster* of sites. See `decisions.md` D1.

## If something here is wrong

This documentation was written before any code existed. Some of it will turn out to be wrong on
contact with a compiler. When that happens, **update the docs in the same PR as the code** and say
what changed. A doc that silently drifts from reality is worse than no doc.

Claims in `references/yung-worldgen.md` are tagged `[OBS]` (read in source), `[INF]` (inferred), or
`[UNVERIFIED]`. Treat the last two as leads, not facts.
