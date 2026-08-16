# YUNG worldgen mods: extracted lessons

Reference notes from reading the source of YUNG's worldgen mods, which solve several of the
problems this project faces. Findings are organized by what they inform.

**This file is the authority, not any local clone.** Clones go stale silently; the pinned commits
below do not. Re-clone from the coordinates in the next section rather than trusting a checkout
that has been sitting on disk.

Every claim is tagged:

- **[OBS]** read directly in source
- **[INF]** concluded from what was read, not stated in the code
- **[UNVERIFIED]** believed but not checked, flagged so nobody treats it as settled

---

## Pinned coordinates

GitHub org is **`YUNG-GANG`**, not `yungnickyoung`. Personal-account URLs 404. Branch name is the
Minecraft version; there is no `main`.

```bash
git clone --depth 1 --branch <BRANCH> https://github.com/YUNG-GANG/<REPO>.git
cd <REPO> && git fetch --depth 1 origin <SHA> && git checkout <SHA>
```

| Repo | Branch | Commit | Version | What it was read for |
|---|---|---|---|---|
| YUNGs-API | `1.21.1` | `aa607b3` | v5.1.6 | jigsaw assembler, structure radius cap, terrain adaptation, exclusion zones |
| YUNGs-API | `1.20` | `79da289` | v4.0.6 | 1.20.1 feature-parity diff |
| YUNGs-API | `26.1.2` | (HEAD) | v6.1.1 | version-drift comparison |
| YUNGs-Better-Caves | `1.20.1` | `a6e9b9e` | v2.0.5 | noise architecture, threshold tapering, chunk locality |
| YUNGs-Better-Caves | `1.16` | `0f5b224` | | post-carve cleanup pass, dropped in later versions |
| YUNGs-Better-Caves | `26.1.2` | `9ee0a39` | v4.1.1 | state-attachment rewrite |
| YUNGs-Better-Fortresses | `1.21.1` | `695784b` | | largest jigsaw structure, exclusion tags |
| YUNGs-Better-Fortresses | `1.20` | `a15eb26` | | 1.20 adaptation syntax |
| YUNGs-Better-Strongholds | `1.21.1` | `57277f7` | | weathering processors, radius budget |
| YUNGs-Better-Strongholds | `1.20` | `1796dd2` | | 1.20 adaptation absence |
| YUNGs-Better-Desert-Temples | `1.21.1` | `34dd2b2` | | room-slot grid, placement rejection |
| YUNGs-Better-Desert-Temples | `1.20` | `9c193f8` | | 1.20 diff |
| YUNGs-Better-Dungeons | `1.21.1` | `f4caabc` | | marker conventions, `DungeonContext` antipattern |
| YUNGs-Better-Mineshafts | `1.21.1` | `78e4655` | | why he left jigsaw |
| YUNGs-Better-Ocean-Monuments | `1.21.1` | `1139c31` | | underwater legs |
| YUNGs-Better-Witch-Huts | `1.21.1` | `bc31686` | | leg processor (cleanest instance) |
| YUNGs-Better-Witch-Huts | `1.20` | `02f5273` | | leg processor parity |
| YUNGs-Roads | `1.21.1` | | | region cache, A* road pathing, debug harness |
| Paxi | `1.21.1` | | | forced datapack loading |

One relevant non-YUNG commit: Better Caves `9f7bfe27a75cbf02372f8233efe1fca4e92ca29f`
(author `williambl`, 2026-07-24), the state-attachment rewrite discussed below.

**Path layouts differ per repo and per branch.** Most are `Common/src/main/java/...`; the 1.16
Better Caves branch predates the multiloader split and is `src/main/java/...` with a `world/`
package where later versions use `worldgen/`. On YUNGs-API, terrain adaptation classes sit in
`terrainadaptation/adaptations/` on 1.21.1 but flat in `terrainadaptation/` on 1.20. Always verify
a path against the checkout rather than assuming.

---

## 1. The 128-block structure radius cap

**The single most important finding. It is a hard vanilla ceiling, not a YUNG choice.** [OBS]

Minecraft's `ChunkGenerator.createReferences` scans only **8 chunks** around a chunk when
collecting structure references. A chunk never learns about a structure start further than 128
blocks away, so outlying pieces are **silently never placed**.

Verified three independent ways:

- Vanilla 1.20.1 at **bytecode** (`javap -c` on a real Forge 47.4.10 artifact): `bipush 8` with
  `chunkpos.x ± 8` and `chunkpos.z ± 8` loop bounds
- Vanilla 1.21.1 decompiled: identical shape
- YUNGs-API both branches: `MAX_TOTAL_STRUCTURE_RADIUS = 128`, enforced on the codec via
  `Codec.intRange(1, MAX_TOTAL_STRUCTURE_RADIUS)` and again in `validateRange`

**Terrain adaptation spends from the same budget.** `validateRange` rejects
`max_distance_from_center + kernelRadius > 128` as a datapack load error. His production
structures sit exactly at the ceiling: Better Fortresses and Better Strongholds on 1.21.1 both use
`max_distance_from_center: 116` with `kernel_size: 24` (radius 12), totalling 128. On 1.20,
Better Strongholds uses `128` with no adaptation at all. Same total, paid differently.

**Practical ceiling: 232 blocks across with adaptation, 256 without.**

> **Project decision:** cap a site at ~232 blocks, single structure. Scale beyond that comes from
> region layout, where a dense core is a cluster of several sites. See `docs/decisions.md`.

---

## 2. Jigsaw: the data model survives, the assembler does not

Across 22 structure JSONs in seven mods, **zero use `minecraft:jigsaw`**. [OBS] All nine jigsaw
structures use `yungsapi:yung_jigsaw`, backed by a ~790-line reimplementation of vanilla's
`JigsawPlacement.Placer`.

He keeps template pools, jigsaw blocks, `PoolElementStructurePiece`, `StructurePiecesBuilder`, and
the `Beardifier`. He replaces the piece-selection loop. What the rewrite adds:

| Addition | Why it matters for a 15-40 building settlement |
|---|---|
| `BoxOctree` collision replacing vanilla's accumulating `VoxelShape` | Vanilla joins every placed box into one growing shape. **[INF]** likely the scaling wall at 40 pieces. Constants: `subdivideThreshold = 10`, `maximumDepth = 3` |
| `max_count` per named piece, structure-wide | "Exactly one town hall, at most two smithies." Vanilla cannot express this |
| Per-candidate placement conditions | `depth`, `altitude`, `piece_in_range`, `piece_in_horizontal_direction`, `mod_loaded`, `random_chance`, `all_of`, `not`, `rotation` |
| `is_priority` | Jumps the weighted draw, guaranteeing a required piece lands |
| `deadend_pool` | Retroactively re-rolls a piece that dead-ended: removes the junction, removes the AABB from the octree, decrements the counter, re-picks from a cap pool |
| Post-assembly `modifiers` | Rewrites already-placed pieces. See §3 |

**He abandoned jigsaw in only two places, neither settlement-shaped** [OBS]:

- **Better Mineshafts**, stated in-source: *"Rotation logic must be handled manually because the
  piece's orientation relies on the surrounding terrain, which can't be determined until
  generation time."* Jigsaw fixes position and rotation before the world exists.
- **Spider Dungeon**, which needs continuous float-angle placement and subtractive
  terrain-reactive carving. No NBT can encode "carve until you hit terrain height."

Neither capability is on this project's requirement list.

**Scale proof** [OBS]: Better Fortresses runs `size: 46`, 15 pools, 177 pool elements, 169 NBT
pieces in production. Better Desert Temples runs 28 pools / 313 elements / 198 NBTs.

**Feature parity on the 1.20 line is complete**, and in real use: `max_count` appears 265 times in
1.20 pool data, `condition` 92, `is_priority` 46, plus `deadend_pool`, `modifiers`,
`ignore_bounds`, `min_required_depth`, and the same BoxOctree constants. [OBS] **Only
`yungsapi:biome` is missing on 1.20.**

> **Project plan:** start on vanilla jigsaw. Expect to need `max_count` and placement conditions
> early, since "exactly one town hall" is a core requirement vanilla cannot express. Budget for
> adopting YUNGs-API or writing an equivalent assembler as a planned step, not an escalation.

---

## 3. Variety mechanisms, cheapest first

All [OBS] in shipped data. These address the "does it still feel varied on the tenth world" problem.

**1. Vanilla `minecraft:rule` processors for weathering.** 130 rule entries across 25 processor
lists, zero Java. Note the direction: NBTs are authored **pristine and fully lit**, and the
processor *subtracts*:

```
stone_bricks --(p=0.30)--> mossy_stone_bricks
stone_bricks --(p=0.20)--> cracked_stone_bricks
cobweb       --(p=0.70)--> air
torch        --(p=0.90)--> air
```

**Author the maximal case and remove, rather than authoring variants.**

**2. Colored placeholder blocks with a probabilistic-then-catch-all rule pair.** He uses **no data
markers at all**: zero `structure_block`, zero `marker`, zero `structure_void` across all 756 NBTs.
Instead a colored glass block gets a probabilistic rule followed by an unconditional catch-all, so
the marker can never survive into the world:

```
gray_stained_glass --(p=0.50)--> chain
gray_stained_glass --(always)--> air
```

Builders see intent in-editor; the world never does. **Write the marker vocabulary down before
anyone authors a piece.** His is inconsistent across his own mods (yellow glass means "leg" in
four of them and something else in a fifth).

**3. Same NBT referenced from multiple pools with different processor lists.** Cheapest multiplier
in the corpus: 9 shell NBTs referenced four times each with different processors yield 36 variants
for three JSON copies. Structurally, Better Desert Temples references each `hall_room` piece from
six pools filtered by connectivity (`_straight`, `_turn_left`, ...). **One building library, several
connectivity-filtered views.**

**4. Weight spread, not uniform weights.** Two idioms: weight `5000` plus `max_count: 1` means
"place exactly once, as soon as possible, then exhausted." Weight `1100` against `1` means "this is
the default and everything else is a rare event you notice."

**5. One parameterized substitution processor, many JSON instances.** 26 of ~86 processors are the
same 15 lines with a different marker and output. The parameterized version takes codec fields
(`target_block`, `target_block_output`, `pillar_states`) and gets instantiated four times in one
list. Write that once; the rest is data.

**6. Post-assembly piece rewriting (`modifiers`).** The most sophisticated mechanism in the corpus
and the most relevant to settlements. A modifier is `{condition, actions[], target_selector}`
applied after assembly. Shipped example, paraphrased: *if nothing is above me and an 8% roll
passes, become a beacon pillar.* That is exactly the shape of "if this building has no west
neighbour, use the gable-end variant" or "if I'm alone in this quadrant, become the landmark."

**7. `fallback` pools, two idioms.** 80 pools fall back to `minecraft:empty`; 24 do not. Corridors
fall back to a dedicated terminator pool. Decoration pools **fall back to themselves**, meaning
"retry, never degrade to air."

### One determinism fact that bears on variety [OBS]

Every processor sources randomness from `structurePlacementData.getRandom(pos)`, which vanilla
resolves to `RandomSource.create(Mth.getSeed(pos))`. **Block-level randomness is a pure function of
absolute XYZ, not the world seed.** The same coordinates give the same result in every world.

Piece *selection* does vary by seed, so layouts differ between worlds. But do not expect seed
variation from the block-detail layer.

---

## 4. Terrain adaptation: three layers at three different times

### Layer 1: deformation during noise generation

`enhanced_terrain_adaptation` generalizes vanilla's `Beardifier` and runs **before any structure
block is placed**, so flattening is free: no post-hoc block editing, no seams. [OBS]

Mechanism: a `kernel_size` cubed float array where each cell is `e^(-d²/kernel_distance)`.
`TerrainAction` is a sign (`CARVE = -1`, `BURY = +1`, `NONE = 0`). `topAction` applies **above the
piece bounding-box minY**, `bottomAction` below; the split is at the box floor, not its middle.

**The 1.20 and 1.21.1 codecs differ materially.** [OBS]

| Field | 1.20 | 1.21.1 |
|---|---|---|
| `kernel_size`, `kernel_distance` | yes | yes |
| carve/bury control | `carves` / `beards` booleans, which only *suppress* a side | `top` / `bottom`, each `carve`/`bury`/`none` |
| `top: bury` | **inexpressible** | yes |
| `bottom_offset` | absent | yes |
| `padding {x, top, bottom, z}` | absent | yes, rotation-aware |
| `aquifer_override` | **absent entirely** | `replace` / `solidify` |

On 1.20 the carve/bury split is hardcoded by the sign of the multiplier, and both booleans default
true, **so `top: carve, bottom: bury` is the 1.20 default.** The recommended pairing survives; only
the syntax changes.

> **Consequence for this project:** on 1.20.1 there is **no data-level fix for aquifer flooding**.
> If a site lands near a water table, carved space floods. Mitigation is placement-time rejection,
> which is now a design requirement rather than a nicety. See `docs/decisions.md`.

**Per-piece opt-out is used heavily**: element-level `{"type": "yungsapi:none"}` appears 122 times
on both branches. Buildings should adapt; street pieces and boundary walls should opt out or use a
smaller kernel so they follow the ground. [OBS]

Vanilla `terrain_adaptation` and `enhanced_terrain_adaptation` are **mutually exclusive**;
declaring both is a datapack load error. [OBS]

### Layer 2: leg processors, at placement time

The entire anti-float mechanism is about 25 lines. [OBS] A marker block on the building underside
is replaced with a support column that descends **only through air and fluid**, stopping at the
first solid block so it never cuts into a hill. Carving is layer 1's job.

Four things to copy exactly:

1. A marker block per support column, authored into the NBT.
2. **The `WorldGenRegion.getCenter()` guard.** Placement runs once per overlapping chunk, so each
   block is processed N times. The guard makes writes idempotent and keeps them inside the
   writable region. Apply it **per destination position**, not per source position, for anything
   writing away from the marker.
3. Descend only through air and fluid.
4. Return the marker's replacement normally so the template is consistent across all passes.

**Bound the descent loop.** His are unbounded (`while y > minBuildHeight`), so a leg over a deep
cave writes hundreds of blocks with two world reads each. Character-identical on 1.20 and 1.21.1.

### Layer 3: placement-time rejection

Rejecting unsuitable ground happens at `StructurePlacement`, not at the structure. [OBS] Better
Desert Temples ships a placement whose codec is byte-identical to vanilla `random_spread` and
overrides only `isPlacementChunk`, querying the `BiomeSource` to reject candidates near ocean or
river.

**This is the right extension point for "reject this candidate for a reason the data model cannot
express."** `exclusion_zone` can only say "not near structure set X." A custom placement can query
biome, sample the heightmap, check slope, and check water table.

### What he actually ships for surface structures [OBS]

`projection: terrain_matching` is used **zero times across all 944 pool elements**. Every element
is `rigid`. **[INF]** `terrain_matching` steps each piece to its own local surface, which breaks
flush connections between adjacent pieces. For a settlement whose buildings share a street plane,
rigid plus adaptation plus legs is the right answer.

Surface strategies in production: Desert Temple projects to `WORLD_SURFACE_WG` then applies
`start_height` of uniform **-24..-4**, burying itself rather than fitting terrain. Witch Hut
projects to the heightmap with `start_height: 1` and drops stilts.

---

## 5. Loot

Loot binds through `LootTable` strings baked into chest block entities **inside the structure
NBT**. [OBS] There is no JSON layer mapping table to piece, and no processor writes chest loot.

Distribution is one table per room archetype, cleanly separated: an `armoury` table appears only in
armoury rooms, `grand_library` only in the library, and so on.

**Directly applicable: author one loot table per building role and bake the id into that building's
chest NBT. Role is already the piece's identity, so loot-by-role costs nothing.**

Three refinements worth stealing:

1. **Mix vanilla tables in**, sometimes in the same building. Cheap familiarity, inherits vanilla
   balance.
2. **Multi-pool tables for tiered rarity in one chest.** A pool rolling `0-2` means "sometimes
   nothing from the rare tier."
3. **Guaranteed prize plus filler.** One pool is a single enchanted item with a mandatory
   drawback; another is four rolls of junk. One sets the emotional beat, the other the volume.

**For capping chests across a site, use `max_count` on the chest-bearing piece**, where the
assembler tracks counts correctly and structure-wide.

---

## 6. Synthesized geometry: making it look intentional

From Better Caves. Directly informs the procedural megastructure layer.

### Taper the threshold, never clip the result [OBS]

**The highest-value technique in the corpus.** Better Caves never applies a bounding box or plane
cut to carved geometry. Every boundary is produced by multiplying the *threshold* by a `0..1` ramp,
so the resulting surface follows the noise rather than the clip plane:

```java
float noiseThreshold = settings.getNoiseThreshold();
if (y >= topTransitionBoundary)
    noiseThreshold *= (float) (y - topY) / (topTransitionBoundary - topY);
if (y < bottomTransitionBoundary)
    noiseThreshold *= (float) (y - bottomY) / (bottomTransitionBoundary - bottomY);
if (smoothAmp < 1)
    noiseThreshold *= smoothAmp;
```

Three independent boundaries in twelve lines: ceiling ramp over 6 blocks, floor ramp over 3, and a
region-border ramp. A fourth use ramps the threshold *up* near the surface to seal caves off.

**Rule: anywhere you would write a comparison against a bound, write a smoothstep against that
bound and multiply it into the density instead.**

### Shape comes from the boolean combination, not the noise [OBS]

Both carvers use the identical primitive: N seeded ridged-multifractal fields, `1 - |simplex|`.
They differ only in how the N values combine:

| Rule | Result |
|---|---|
| **AND** of all fields >= threshold | filaments, tunnels |
| **Product** of all fields < threshold | cavities with walls and pillars left standing |

A single-field control at the same threshold produces amorphous blobs. Same field, same threshold,
categorically different character. **One noise primitive plus a boolean-operator selector is the
cheapest structural variety available.**

### Anisotropy and threshold are orthogonal [OBS]

Sampling at `GetNoise(x*xzCompression, y*yCompression, z*xzCompression)` with shipped configs
varying xz from 0.6 to 1.6 and y from 1.1 to 5.0, independently of threshold. **Threshold controls
volume; anisotropy controls form.** That is how a spire reads vertical and a mesa horizontal from
the same erosion noise without retuning coverage.

### Express designer-facing parameters as percentiles [OBS]

A fitted cubic approximation of the simplex noise CDF is carried as a constant, documented as
"max margin of error is around 2%", and used to convert "this carver gets 11.5% of the world" into
correct noise bounds. Raw noise thresholds are violently non-linear (0.90 → 19.6% carved, 0.95 →
5.1%, 0.98 → 0.8%), so percentile space is the only sane designer interface.

### Post-carve cleanup, present in 1.16 and dropped later [OBS]

The 1.16 branch ran a fixup on every carved block that the modern rewrite dropped in favor of
vanilla aquifers and cave features:

- unsupported `SAND` above → `SANDSTONE`, `RED_SAND` → `RED_SANDSTONE`, `GRAVEL` → `ANDESITE`
- if the removed block was the biome's top block, push that top block down one so the floor is
  grass or sand, not exposed stone
- refuse to carve if any neighbour is water, so tunnels never breach a lake
- refuse to carve leaves, wood, dirt under wood, farmland, or grass path
- place a magma/obsidian transition layer above lava

**This list generalizes into a "looks intentional" checklist**: after boolean subtraction, sweep the
boundary and fix physically implausible results; treat the *floor* differently from the walls;
never cut into pre-existing features; add a thin material transition band at contact surfaces.

**[INF]** the 1.16 version's underground feel is materially better for this reason, and the modern
approach only works because vanilla 1.18+ does much of that work now.

### Emit a mask, decorate downstream [OBS]

Better Caves places no ores, no dripstone, no lichen. It sets a carving mask and lets vanilla
features consume it. **Separate "where is the void" from "what decorates the void."** Makes the
generator testable without a decoration pass and keeps compatibility for free.

---

## 7. Chunk locality

### Pure function of global coordinates, with a globally-aligned interpolation lattice [OBS]

The noise carver has **no cross-chunk logic at all**. Every sample is taken at absolute world
coordinates; determinism comes from the world seed plus fixed per-generator offsets.

The interpolation could have produced seams and does not, because the lattice is aligned in global
space: the subchunk size is `4`, a divisor of 16; spans are `[S, S+3]` where `S` is always ≡ 0
mod 4 globally; and the corner samples land exactly on `S` and `S+3` rather than being
interpolants.

**Rule: make the interpolation stride a divisor of the chunk width and anchor it to global
coordinates.**

### Bounded-radius origin re-simulation, for anything spanning chunks [OBS]

The pattern for features larger than a chunk, used for ravines:

1. Fix a maximum feature radius `R` in chunks. Every chunk iterates all candidate origin chunks in
   `[-R, +R]²` around itself. `R = 8` bounds features at 128 blocks.
2. For each candidate origin, seed an RNG **purely from `(worldSeed, originChunkX, originChunkZ)`**,
   never from the chunk being generated.
3. Run the full decision and geometry, but write only blocks landing inside the chunk currently
   being generated.
4. Cost is `(2R+1)²` re-simulations per chunk, 289 at `R = 8`, **so step 2 must early-out cheaply**.
   Hash-check the origin first; build geometry only after.

### Positional RNG forks, not seed arithmetic [OBS]

Use `PositionalRandomFactory.fromHashOf(name)` per subsystem and `.at(x, y, z)` per position.

An older Better Caves version used `rand.setSeed(seed ^ chunkPos.x ^ chunkPos.z)`, which collides
catastrophically: `(x=1, z=2)` and `(x=2, z=1)` produce identical streams. **Never XOR coordinates
into a seed.**

### Cross-stage state belongs on a long-lived vanilla object [OBS]

This is a trap worth understanding, because YUNG fell into it, fought it with four mixins, and
still had it break.

The 1.20.1 and 1.21.1 branches thread a `ServerLevel` reference through worldgen stages using a
**long-lived `ThreadLocal`**, propped up by four mixins including one that rewrites every
`ChunkStatus.GenerationTask` in a try/finally and another that re-pushes the value inside
`doFill`/`doCreateBiomes` because those run on new threads. Commit `9f7bfe2` replaced it, quoting
the message:

> *"Removing the need for long-lasting ThreadLocals which broke sometimes even in the absence of
> other mods."*

The fix attaches state to `RandomState` via a **duck interface**, chosen because (from the mixin's
own javadoc) *"RandomState is preserved throughout world generation for a given dimension."*

Two things to know:

- **That fix lives only on the `26.1.2` branch.** `git branch -r --contains 9f7bfe2` returns
  `origin/26.1.2` only. Users on 1.21.1 and 1.20.1 still run the code he documented as broken.
- **The fix uses `ScopedValue.CallableOp`, which is the Java 25 final API.** Verified by
  compilation: absent entirely on Java 17, and `CallableOp` does not exist in the Java 21 preview.
  His `gradle.properties` confirms `java_version=25` on that branch, `21` on 1.21.1, `17` on 1.20.1.

**The two mechanisms are separable, and only one needs a modern JDK:**

- The **duck interface on `RandomState`** is pure Mixin and works on any Java version. Portable.
- The **`ScopedValue`** exists only to smuggle settings into `RandomState`'s constructor. Its scope
  is a single bind-call-unbind on one thread, which is exactly the case a plain `ThreadLocal` in
  try/finally handles safely. The *old* ThreadLocals broke because they were long-lived across
  stages on a shared pool.

**Better still, there is a formulation needing neither.** Vanilla `ChunkMap` retains its
`RandomState` in a field on every version in our matrix [OBS, from Mojang official mappings]:

| MC | Field | Accessor |
|---|---|---|
| 1.20.1 | `RandomState randomState` (obf `u`) | `randomState()` (obf `c`), line 222 |
| 1.21.1 | `RandomState randomState` (obf `v`) | `randomState()` (obf `c`), line 219 |

Field name is stable 1.20.1 through 26.2. So: `@Inject` at `ChunkMap.<init>` TAIL, where
`ServerLevel` is a constructor parameter and the `RandomState` is already built, cast to the duck
interface and set the field. **Both are in the same frame, so there is nothing to transfer and the
problem never arises.**

Two boundaries [INF]: this covers only `RandomState` instances built by `ChunkMap`, so instances
from datapack reloads or world-creation previews read null and that path must be a clean no-op.
And the `ChunkMap.<init>` descriptor churns across versions, which is a Stonecutter conditional on
a *signature* rather than two different mechanisms, and it fails loudly at mixin apply time.

> **Parser warning for anyone re-verifying this:** Mojang mappings put a
> `# {"fileName":"ChunkMap.java",...}` comment at column 0 immediately after the class
> declaration. Any parser treating "line does not start with whitespace" as "next class" terminates
> the block early and reports the field as absent. Two independent parsers hit this.

---

## 8. Compatibility and extension patterns worth copying

**Extend the codec to turn a pointer into a mergeable tag.** [OBS] The highest
leverage-per-line thing in the codebase. His exclusion zone differs from vanilla in one call:
`RegistryFileCodec.create(...)` becomes `RegistryCodecs.homogeneousList(...)`, so `other_set`
accepts a `#tag` instead of a single id. The payoff: **any mod or datapack can make his structure
move aside by dropping one JSON file**, no code and no dependency. Vanilla's single-id form forces
downstream packs to override the whole structure set.

> Ship a `#pgmacd_worldgen:site_avoid` tag on day one.

Caveat [OBS]: the range check behind it is a naive `(2n+1)²` scan, 441 tests at `chunk_count: 10`,
**per set in the HolderSet**. [INF] There is no recursion guard, so two sets referencing each
other's tags recurse at 441x branching. Add a depth cap.

**Ship empty tags as extension points.** [OBS] YUNGs-API ships four tags that are literally
`{"replace": false, "values": []}`, consumed by four ~15-line mixins that suppress vanilla
decorators (deltas, magma, vines, basalt columns) inside tagged structures. The API populates none
of them; *consumers* write into the API's namespace. This solves exactly the problem of biome
decorators running after structures are stamped and gouging holes in finished buildings.

**Cross-mod integration as data.** [OBS] A 33-line `mod_loaded` condition plus a public registry
for condition types means a pool element can carry
`{"type": "yungsapi:mod_loaded", "modid": "create"}`. The platform's `isModLoaded` is called from
exactly one place in the entire workspace: this condition.

**Optional biome tag entries.** [OBS] Every third-party reference is
`{"id": "...", "required": false}`, and he pairs `#forge:is_X` with `#c:X`. Missing mods never break
datapack load.

**Draw a hard line: config for non-worldgen, datapack for worldgen.** [OBS] Better Fortresses has
exactly **one** config option. Spacing, separation, salt, biomes, weights, and loot are
datapack-only. No config value is read inside any `Structure`, `StructurePlacement`, or codec.

> **This project deviates deliberately:** configurable per-dimension density is a stated
> requirement. The safe shape is a custom `StructurePlacementType` whose `isPlacementChunk`
> consults a config singleton. Note we are ahead of his precedent here, not following it.

**Mixin restraint.** [OBS] Across all repos: zero `@Overwrite`, zero `@ModifyArg`, zero
`@ModifyVariable`. He is actively migrating `@ModifyConstant` to `@WrapOperation` and
`@Inject`+`setReturnValue` to `@WrapMethod`, and uses `require = 0` where degradation beats
crashing. **Adopt `@WrapOperation`/`@WrapMethod` from the start.**

**Every mixin into worldgen internals is a per-version tax.** [OBS] The 1.21.1 → 26.1.2 churn was
62 files, and mixin changes were the expensive category: one had to change injection *strategy* and
prefix every duck method with a namespace.

---

## 9. Things not to copy

**No tests, no CI, anywhere.** [OBS] Zero `.github/`, zero `src/test`, zero `@GameTest`, zero
`junit` across every repo. One repo declares a `gameTestServer` run config that would crash if
invoked, since there are no tests. **With eight build targets this is not survivable; the minimum
bar is a headless worldgen smoke test per target at a fixed seed.**

**Triplicating config per loader.** [OBS] Every option written three times and baked into a common
POJO. The cost is visible: YUNGs-Roads on Fabric **silently loses 23 of 25 options** because the
Fabric bake method handles one field where the NeoForge one handles 24.

**`ThreadLocal` holding `WeakReference<Integer>` counters** to cap chests per structure. [OBS]
Three defects: its scope is per `placeInWorld` call (per *piece*, not per structure, despite the
javadoc), `WeakReference<Integer>` is pointless below 127 and harmful above where the ref can clear
and silently return 0, and it makes results order-dependent. **Use `max_count` instead.**

**Writing outside the chunk being generated.** [OBS] One mod iterates each piece's entire local
volume on every chunk pass, has raw `setBlock` leaks outside the chunk box, catches
`NullPointerException` around out-of-range chunk reads, and ships a mixin that **silences vanilla's
own "Detected setBlock in a far chunk" warning**. Copy the opposite pattern from the same author's
Spider Dungeon: compute chunk-local loop bounds up front, clamp to `0..15`, add a redundant in-loop
guard.

Relevant hard limit [OBS]: the `FEATURES` generation step declares `blockStateWriteRadius(1)`, so
**any site-boundary blending at Feature stage must fit in ±1 chunk**. Wider needs the density
function route.

**Nine near-identical copy-pasted leg processors** differing only in marker and fill block, when a
parameterized version already exists elsewhere in the same codebase. Write the parameterized one.

**Vanilla suppression with no opt-out.** [OBS] One mod's disable has no config gate and matches on
`StructureType` rather than id, killing **any** third-party structure of that type. Also, each
disable needs a paired mixin on `LocateCommand`, because suppressing generation leaves the
structure registered and `/locate` searches forever.

**Persisting generated data with no version stamp.** [OBS] Region files written once, never
invalidated, while config is an input to their generation. Retuning silently applies only to
unvisited regions. Written uncompressed and non-atomically.

**Debug state shipped enabled**, with `DEBUG_MODE = true` in a released constant and six debug
doubles per node as a *required* NBT field.

---

## 10. The debug harness, which is worth building early

[OBS] Two independent examples, both cheap and both high-value for a multi-generator system:

- Better Caves branches to a `debugCarveBlock` that paints each generator's contribution in a
  distinct block type and clears everything else to air. **Two `if` branches in the write path.** A
  debug world then shows exactly which generator owns which volume.
- YUNGs-Roads renders at **1 GUI pixel = 1 chunk** over the F3 overlay, and persists the A* cost
  breakdown of every node (`f, g, h, pathFactor, slopeFactor, altitudeFactor`) so you can stand
  somewhere and see why the path chose that route.

What makes the second trustworthy: population is a side effect of the *real* code path, so a
disk-loaded region paints identically to a freshly generated one. **[OBS]** its data never leaves
the server, so it is singleplayer only.

---

## Known gaps in these notes

- **[UNVERIFIED]** YUNGs-API `1.20` builds against Forge 46.x (a 1.20 Forge; 1.20.1 is 47.x) and
  declares 1.20.1 support via a `compatible_versions` label. That the artifact actually *runs* on
  1.20.1 is his claim, not something anyone tested. Smoke-test the jar before depending on it.
- **[INF]** `top: carve, bottom: bury` is the recommended pairing for settlements, reasoned from
  the kernel math. No mod of his uses that pair on the 1.21.1 syntax, so it is untested there. It
  is the default on 1.20.
- Loot binding, the weathering idiom, marker conventions, and NBT dimensions were verified on the
  `1.21.1` line and **assumed** to hold on `1.20`. The formats are unchanged between branches, but
  that is inference.
- Vanilla's exact handling of out-of-region `setBlock` (no-op versus drop) was inferred from the
  existence of the suppression mixin, not read in `WorldGenRegion.ensureCanWrite`.
