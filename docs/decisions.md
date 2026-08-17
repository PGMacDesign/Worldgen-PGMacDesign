# Decisions

Settled decisions with their reasoning. **Do not re-litigate these.** If you believe one is wrong,
raise it and stop rather than quietly building something different.

Each entry records what was decided, why, and what was rejected. The rejected options matter: they
are the ones someone will otherwise rediscover and propose again.

---

## D1. A site is capped at ~232 blocks across, as a single structure

**Decided.** Sites and horizon landmarks register as real Minecraft structures with their own
`structure_set`, and a site's footprint stays within a 116-block `max_distance_from_center` plus a
24-block terrain-adaptation kernel.

**Why.** Minecraft's `ChunkGenerator.createReferences` scans only **8 chunks** around a chunk when
collecting structure references, so no structure can reliably exceed a **128-block radius**. Pieces
beyond that are silently never placed. Verified three ways: vanilla 1.20.1 at bytecode (`bipush 8`
with `chunkpos ± 8` loop bounds, against a real Forge 47.4.10 artifact), vanilla 1.21.1 decompiled,
and YUNGs-API's own `MAX_TOTAL_STRUCTURE_RADIUS = 128` enforced on its codec.

Terrain adaptation spends from the same budget. YUNG's largest production structures sit exactly at
the ceiling: `max_distance_from_center: 116` with `kernel_size: 24` (radius 12) totals 128.

**Not tight.** Better Fortresses fits 169 authored pieces inside that budget.

**Rejected: core structure plus co-located satellites.** Reaches any size but adds placement
coordination, road hookup, and cross-satellite archetype consistency for a need we do not have yet.
Moving to this later is cheap.

**Rejected: unbounded region cache** (the YUNGs-Roads model). Forfeits `/locate`, structure
references, spawn overrides, and the vanilla beardifier, all four of which would need
reimplementing. Unwinding this later is not cheap.

**Consequence.** Scale beyond one site comes from region layout: a dense core is a *cluster of
several sites*, not one enormous one.

---

## D2. Placement rejects unsuitable ground, including high water table

**Decided.** Ship a custom `StructurePlacement` that overrides `isPlacementChunk` and rejects
candidate chunks on both **slope** and **water table**.

**Why the water-table half.** `enhanced_terrain_adaptation` on the 1.20 line has **no
`aquifer_override` field** (the `aquiferoverride` package does not exist there; it was added later).
So on 1.20.1, if a site lands near a water table, carved space floods and **there is no data-level
fix**. Since 1.20.1 is the primary play target and the failure mode is a visibly flooded settlement,
prevention at placement time is the only option.

**Why it is cheap.** A custom placement is already required for the slope check. This stacks onto
work that is happening regardless.

**Precedent.** YUNG's Better Desert Temples ships a placement whose codec is byte-identical to
vanilla `random_spread` and overrides only `isPlacementChunk`, querying the `BiomeSource` to reject
candidates near ocean and river.

**Rejected: accept the flooding.** Highly visible defect on the primary target, with no recovery
once a world has generated.

---

## D3. Mod id is `pgmacd_worldgen`, display name `PGMacD WorldGen`

**Decided.** Forge requires mod ids to be lowercase and match `[a-z][a-z0-9_]{1,63}`, so the
originally requested `PGMacD_WorldGen` is split across the two fields: `mod_id=pgmacd_worldgen` and
`mod_name=PGMacD WorldGen`.

---

## D4. MC3DPrint is required in v1; RFTools Dimensions is never a dependency

**Decided.** MC3DPrint is a hard dependency for the first release, relaxed to optional once a
vanilla-template content provider exists. RFTools Dimensions is **never** a dependency in either
direction.

**Why require MC3DPrint.** It guarantees a content floor and halves the v1 testing surface. It also
covers all eight target versions and shares an author, so depending on it costs nothing structurally.

**Why start strict.** Sequencing, not architecture. **Required to optional is non-breaking**, since
affected users already have both mods installed. Optional to required breaks every existing install.
Starting strict and relaxing is the lower-risk direction.

**Why RFTools is different.** It exists on only **two of our eight targets** (`1.20` for Minecraft
1.20.1 Forge, and `1.21_neo` at version `1.21-12.0.4`, still marked beta). Depending on it would cap
the project at a quarter of its intended version coverage and tie two of those versions to someone
else's beta.

**What the dependency does not buy.** It does not remove the synthesizer. MC3DPrint contains nothing
at horizon scale, so the awe layer is procedural either way. The dependency simplifies the
*building* layer only.

**Consequence.** The content provider abstraction is built from day one regardless, because it is
what makes agnostic discovery work. Relaxing the dependency later means implementing one more
provider, not an architectural change.

---

## D5. Content is discovered at runtime and selected by metadata, never by name

**Decided.** No asset is ever referenced by name in code. No enums of blueprint names, no hardcoded
lists, no switch on asset id. The engine asks for "a medium residential building that sits on flat
ground," never for `bakery`.

**Why.** It is what lets a newly added blueprint appear in worlds without shipping a mod update, and
MC3DPrint's community submission pipeline means the library grows without maintainer effort.

**Consequence.** Metadata resolves in three tiers so unlabeled content still places sensibly:
declared (side-car manifest), inferred (block-composition heuristics: furnace plus anvil implies
blacksmith), and intrinsic (dimensions and required mods, always available from the asset).

---

## D6. Placement metadata lives in a side-car manifest, not in the blueprint format

**Decided.** Do not extend MC3DPrint's blueprint format. Terrain fit, role, rarity weight, and theme
affinity live in a manifest this mod owns.

**Why.** Keeps worldgen concerns out of a printing mod, avoids versioning a format with other
consumers, allows annotating assets this mod does not own (including vanilla templates), and means
community submitters never need to know worldgen exists.

---

## D7. Start on vanilla jigsaw, but budget for replacing the assembler

**Decided.** Site composition starts on Minecraft's jigsaw system. Replacing the *assembler* is a
planned step, not an escalation of last resort.

**Why start there.** Jigsaw already does "settlement of buildings connected by streets, fitted to
terrain," because that is how villages work. Across YUNG's seven structure mods, he abandoned jigsaw
in only two places, neither settlement-shaped: Better Mineshafts (needs rotation decided at
generation time from surrounding terrain, which jigsaw fixes before the world exists) and Spider
Dungeon (continuous float-angle placement with subtractive terrain-reactive carving).

**Why expect to replace the assembler.** Across 22 of his structure JSONs, **zero use
`minecraft:jigsaw`**. All nine jigsaw structures use his own type, backed by a ~790-line
reimplementation. Vanilla's *data model* survives; vanilla's *assembler* does not. He needed
`max_count` ("exactly one town hall"), which vanilla cannot express and which is a core requirement
here, and he replaced vanilla's accumulating `VoxelShape` collision with an octree, which is
plausibly the scaling wall at 40 pieces.

---

## D8. Cross-stage worldgen state attaches to `RandomState` via a duck interface

**Decided.** Attach per-dimension worldgen state by `@Inject` at `ChunkMap.<init>` TAIL, grabbing
`randomState()`, casting to a duck interface, and setting a `@Unique` field. **No `ThreadLocal`, no
`ScopedValue`.**

**Why.** `ServerLevel` is a constructor parameter of `ChunkMap` and the `RandomState` is already
built at TAIL, so both are in the same frame and **there is nothing to transfer across a stack
boundary.** Verified in Mojang official mappings that `ChunkMap` retains `RandomState` in a field on
1.20.1 (obf `u`, accessor `randomState()` obf `c`) and 1.21.1 (obf `v`, same accessor), with the
field name stable through 26.2.

**Why not the alternatives.** YUNG shipped a long-lived `ThreadLocal` for this, propped it up with
four mixins, and it still broke; his own commit message says it "broke sometimes even in the absence
of other mods." The replacement uses `ScopedValue.CallableOp`, which is the **Java 25 final API**
(verified by compilation: absent entirely on Java 17, and `CallableOp` does not exist in the Java 21
preview), so it would compile on roughly one of our eight targets.

**Caveats to handle.** This covers only `RandomState` instances built by `ChunkMap`; instances from
datapack reloads or world-creation previews will read null, so **the null path must be a clean
no-op, not an NPE.** The `ChunkMap.<init>` descriptor churns across versions, which is a Stonecutter
conditional on a *signature* rather than two different mechanisms, and it fails loudly at mixin
apply time.

---

## D9. Density is config-driven, per layer and per dimension

**Decided.** All shipped frequencies are defaults. Every layer is tunable per dimension, in both
directions, up to saturation.

**Why per layer.** Wanting frequent small finds while keeping megastructures rare is a reasonable
preference; a single multiplier would couple them.

**Why it is nearly free.** Since sites are real structures (D1), the config values feed straight into
`RandomSpreadStructurePlacement(spacing, separation, ...)`. This is not a translation layer; it is
the engine's own placement parameters exposed directly.

**Deliberate deviation from prior art.** YUNG exposes **no** spacing, separation, salt, or dimension
config in any of his seven mods; worldgen is datapack-only for him. Configurable density is a stated
requirement here, so we are ahead of his precedent rather than following it. The safe shape is a
custom `StructurePlacementType` whose `isPlacementChunk` consults a config singleton.

**Must be documented, not fixed.** Worldgen settings only affect chunks that have not generated yet.
Raising density in an existing world produces a visible seam: sparse where the player has explored,
dense beyond the frontier. This is a property of Minecraft and cannot be engineered away. State it
wherever density is surfaced, or players will file it as a bug.

---

## D10. Build order starts at M1, not M0

**Decided.** Begin at M1 Foundations. Run the M0 spikes when there is something worth looking at.

**Why.** Two of the three M0 spikes cannot be completed by an agent alone. PGM-184's entire output is
a human visual judgement, and PGM-185 needs a running Minecraft with RFTools installed. M1 is
agent-completable end to end.

---

## D11. Repo is separate, cloning MC3DPrint's build scaffolding

**Decided.** A new repository with its own mod id and jar, starting from a copy of MC3DPrint's
multi-version build setup rather than inventing one.

**Why.** Standing up an eight-target build from scratch is weeks of build engineering before a line
of worldgen gets written. MC3DPrint has already solved it: Stonecutter with seven NeoForge nodes plus
a Forge legacy branch, version seams via `//? if >=1.21.5` comment swaps in a `compat/` package, CI
that builds and attaches all jars on release, JDK 17 and 21 handling, and a test suite that runs on
every node.

**Rejected: a second jar inside the mc3dprint repo.** Faster, but scope creep in a repo with a
currently crisp identity, and worldgen users would inherit a printing mod's release cadence.

---

## Open, deliberately

These are not decided and should not be treated as settled.

- **Does synthesized geometry actually look good?** The largest unvalidated assumption in the
  project. See PGM-184. It cannot be reasoned about, only looked at.
- **Is jigsaw expressive enough for walled towns with plazas and real variety?** The empirical part
  of D7. The ten-worlds variety test in PGM-197 is the decision point.
- **Road chunk-locality in practice.** The algorithm is textbook; deriving a road network per region
  purely from the seed, so any chunk can independently ask "does a road cross me," is the part with
  unknown pain. A documented fallback exists: short spurs radiating from sites, which stay
  chunk-local.
- **Whether YUNGs-API's `1.20` branch actually runs on 1.20.1.** It builds against Forge 46.x (a 1.20
  Forge; 1.20.1 is 47.x) and declares 1.20.1 support via a `compatible_versions` label. That the
  artifact runs correctly is the author's claim, untested by us. **Smoke-test the jar before
  depending on it.**
