# Work plan

Full mirror of the Linear project, so this repo is workable on its own. Linear is the live status;
this file is the reasoning and the acceptance criteria.

Linear project **Worldgen-PGMacDesign**, team `PGM`:
<https://linear.app/pgmacdesign/project/worldgen-pgmacdesign-aa1ac6988c20>

**Start at M1.** See `decisions.md` D10 for why the M0 spikes come later.

---

## M0 Validation

Throwaway spikes. All code here is disposable; do not build on it.

### PGM-184 Spike: synthesizer visual quality

The largest unvalidated assumption in the project. Does a procedurally synthesized megastructure
read as awesome, or as programmer art? Cannot be reasoned about, only looked at.

**Needs a human to judge.** Build the harness, capture screenshots from ground level *and* flight
altitude, then the user decides.

**Critical methodology: spike the primitive and the damage pass together.** Testing a clean
geometric primitive alone produces a false negative and leads to wrongly abandoning the approach.

Generate at least: a colossal ring or arch (120-150 blocks across), an obelisk or spire (80-120
tall), and a terrain-scale sculpt (a mountain carved into a stepped ziggurat). Each in a clean and a
damaged variant.

Five proven techniques to test rather than inventing an approach are recorded in
`references/yung-worldgen.md` §6: threshold tapering instead of hard clips, boolean combination of
ridged fields, anisotropy separate from threshold, a debug visualizer, and a post-generation cleanup
pass.

### PGM-185 Spike: prove custom worldgen fires inside an RFTools dimension

Needs a running Minecraft with RFTools Dimensions. Prove both paths: a marker **feature** via biome
modifier, and a marker **structure** with a `structure_set` that `/locate` can find. Confirm on
1.20.1 Forge and spot-check one NeoForge node.

Expected to work: RFTools injects its own features via a plain `forge:add_features` biome modifier,
and its `possibleStructureSets()` override is commented out so its dimensions fall back to default
placement across the whole structure-set registry.

### PGM-186 Spike: confirm vanilla structure templates are loadable at runtime

Can the mod load Minecraft's own structure NBTs through `StructureTemplateManager`, and at what
paths? Determines whether the MC3DPrint dependency can ever be relaxed (D4). Lower priority: nothing
is currently blocked on it.

---

## M1 Foundations

Nothing player-visible ships here. **This is where to start.**

### PGM-187 Bootstrap repo with 8-target multi-version build

Mod id `pgmacd_worldgen`, display name `PGMacD WorldGen`, MIT.

Clone MC3DPrint's build scaffolding rather than inventing one (D11): Stonecutter with seven NeoForge
nodes plus a `legacy/1.20.1` Forge branch, version seams via `//? if >=1.21.5` comment swaps in a
`compat/` package, CI that attaches all jars on release, JDK 17 and 21 handling.

**Done when:** all 8 targets compile, all 8 boot a game test server, MC3DPrint declared as a required
dependency on every node, CI green, and a CLAUDE.md capturing the build layout so nobody rediscovers
it.

Adopt "every feature ships on all 8 targets" from day one. Retrofitting version parity is far more
expensive.

### PGM-188 Content provider interface and agnostic asset discovery

The abstraction behind D5. Small but load-bearing.

Enumerate assets at runtime, fetch by opaque handle, report provider availability. Implement the
MC3DPrint provider (reads `.blueprint` files directly; no API on either side since both formats share
an owner) and stub the vanilla-template provider.

Filter by `Blueprint.requiredMods()` so assets needing absent mods are never selected.

**Done when:** adding a new blueprint file makes it selectable with no code change, proven by test.

### PGM-189 Asset metadata: manifest schema, inference, intrinsic fallback

Side-car manifest per D6, with three-tier degradation per D5.

Fields at minimum: terrain fit (surface, buried, floating, submerged, cliff-anchored), role
(residential, civic, industrial, agricultural, defensive, ritual, decorative), size class, rarity
weight, theme affinity.

**Done when:** an unlabeled blueprint dropped in still places sensibly, demonstrated.

### PGM-190 Register sites as Minecraft structures, with density config

The central architectural decision. Sites and landmarks are real structures with their own
`structure_set`, not biome-modifier features. Small wilderness finds stay features.

Inherits spacing, separation, exclusion zones against vanilla structures, terrain adaptation,
`/locate`, and datapack tunability.

Config shape (D9), feeding `RandomSpreadStructurePlacement` directly:

```toml
[density.default]
  siteSpacing            = 200   # average chunks between sites
  siteSeparation         = 120   # minimum chunks between sites
  landmarkSpacing        = 320
  wildernessFindSpacing  = 40
  roads                  = false

[density.minecraft_overworld]
  siteSpacing            = 200   # set to 20 for a theme-park overworld

[density.rftoolsdim]
  siteSpacing            = 24
  landmarkSpacing        = 40
  roads                  = true
```

**Also here:** ship a `#pgmacd_worldgen:site_avoid` structure-set **tag** for the exclusion zone, so
downstream packs can append with `"replace": false` rather than overriding the whole set. Requires
extending vanilla's codec (`RegistryFileCodec.create` becomes `RegistryCodecs.homogeneousList`). Add
a recursion depth cap; the underlying range check is a naive `(2n+1)²` scan per set.

**Document the ungenerated-chunks caveat** wherever density is surfaced (D9).

### PGM-218 Cross-stage worldgen state attachment

Implement D8: duck interface on `RandomState`, populated by `@Inject` at `ChunkMap.<init>` TAIL.

**Done when:** state is reachable from every worldgen stage on all 8 targets, the null path (datapack
reload, world-creation preview) is a clean no-op, and the version-conditional is confined to the
constructor descriptor.

### PGM-219 Testing baseline

**None of YUNG's seven repos has any tests or CI at all.** Zero `.github/`, zero `src/test`, zero
`@GameTest`. With eight targets that is not survivable.

Minimum bar: a headless worldgen smoke test per target at a fixed seed, plus a JUnit suite that runs
on **every** node rather than only the newest. A forward node that cannot compile the test sources is
a real failure, not an accepted limitation.

---

## M2 Generators

First point where something is worth looking at in game.

### PGM-191 Synthesizer: terrain-scale sculpting

Best awe-per-effort in the design. Build before the other synthesizer families.

Raise and carve landforms into obviously artificial shapes using the world's own blocks: a mountain
terraced into a stepped ziggurat, a spiral peak, a mesa cut into concentric rings.

Expose decoration anchor points so the assembler can place an authored building on the summit. Scale
from math, detail from the library.

Deterministic from seed plus position. Chunk-safe. Damage and weathering are not optional.

### PGM-192 Synthesizer: primitive megaforms

Colossal rings, arches, obelisks, shattered domes, floating monoliths. Voxelized primitives with
boolean operations plus an erosion pass. Scale is a parameter, not a constant.

### PGM-193 Assembler: blueprint placement with terrain fitting

Stamps provider assets with block states and connections intact, fitted to terrain.

Terrain fitting is the hard part: foundation blending on uneven ground, footprint levelling with a
graded transition, four-way rotation with slope-aware selection, and **placement rejection** when no
orientation fits. Placing badly is worse than not placing; the site composer needs a clean signal to
try a different asset.

Use `rigid` projection, never `terrain_matching`. YUNG uses `rigid` on all 944 pool elements;
`terrain_matching` steps each piece to its own local surface and breaks flush connections between
adjacent pieces.

### PGM-194 Post-pass: decay and weathering

Three intensity levels (living, abandoned, ancient) consumed by site archetypes.

**Author pristine and subtract.** YUNG authors NBTs fully intact and lit, then processors remove 90%
of torches and convert 30% of stone bricks to mossy. Cheaper than authoring variants.

Substitution tables data-driven so pack authors can extend them. Removal biased by exposure and
height, not uniformly random. Vegetation intrusion varies by biome.

### PGM-195 Post-pass: loot injection by building role

Post-placement container scan, then assign loot tables by building role and site archetype.

**Role mapping is free** because role is already the piece's identity. Three refinements worth
stealing: mix vanilla tables in for familiarity and inherited balance; multi-pool tables with a `0-2`
roll pool meaning "sometimes nothing from the rare tier"; a guaranteed-prize pool paired with a
filler pool.

For capping chests across a site, use `max_count` on the chest-bearing piece.

### PGM-196 Post-pass: entry signals

A hard placement rule, not decoration. **Every placed thing must advertise itself at flight
altitude**: beacon beam, glow, distinctive silhouette, lit cave mouth, terrain scar, or a road
leading to it.

Corollary: underground content is viable *provided the entrance is marked*. Unmarked buried content
is invisible content and should not be generated at all.

Signals need a diegetic reason. Test by flying, not from the ground.

### PGM-220 Debug harness

Build early; it is what makes a multi-generator system tunable.

Two proven patterns: paint each generator's contribution in a distinct block type and clear
everything else to air (two `if` branches in the write path), and render at 1 GUI pixel per chunk
over the F3 overlay with the cost breakdown of placement decisions persisted and surfaced in-world.

What makes it trustworthy: population must be a side effect of the **real** code path, so a
disk-loaded region renders identically to a freshly generated one.

---

## M3 Composition

The long pole, and where the design lives or dies.

### PGM-197 Site composition via jigsaw

15-40 buildings with streets, a boundary, a central feature, terrain blended underneath, loot by
role. Capped at ~232 blocks (D1). Start on vanilla jigsaw, expect to replace the assembler (D7).

**Variety mechanisms, cheapest first** (all in `references/yung-worldgen.md` §3): vanilla
`minecraft:rule` processors for weathering; colored placeholder blocks with a
probabilistic-then-catch-all rule pair (YUNG uses **no data markers at all**); the same NBT
referenced from multiple pools with different processor lists; deliberate weight spread rather than
uniform weights.

**Write the marker block vocabulary down before anyone authors a piece.** YUNG's is inconsistent
across his own mods.

**Pick one module size and one wall thickness up front.** Zero of his 756 NBTs are chunk-aligned;
chasing alignment buys nothing.

**Done when:** ten sites from different seeds feel distinct. Attach screenshots. If that fails, that
is the signal to escalate beyond jigsaw; say so rather than shipping something copy-pasted.

### PGM-198 Site archetypes: living, abandoned, ancient

A coordinated parameter set applied across a whole site, not per building: decay intensity, loot
tier, mob and lighting behaviour, building role mix, vegetation, entry signal style.

One asset library, three moods, driven by post-processing rather than three authored sets.

### PGM-199 Region layout: density regions and site clustering

Density is a **spatial variable, not a global constant**. Dense cores (clusters of sites), sparse
wilderness between, hero landmarks out in the gaps.

Deterministic region partitioning from seed, chunk-local so a chunk resolves its own region without
neighbours.

**Sampler choice is the design lever:** cellular noise returning a per-cell constant gives hard-edged
polygon regions that switch instantly; smooth noise with banding and explicit deadzones gives sparse
islands with feathered edges. Use the first for tiling zones, the second for rare features in mostly
ordinary terrain.

Express designer-facing thresholds as **percentiles**, not raw noise values. Fit the CDF once and
store it; raw thresholds are violently non-linear.

Solve chunk-local determinism here; PGM-200 reuses whatever this establishes.

### PGM-200 Road network connecting sites

Second-riskiest item after synthesizer quality. A* over a terrain cost grid is textbook; **chunk
locality is not.** A road spanning thousands of blocks cannot see its own path.

Approach: deterministic region-level precomputation, deriving the network from seed and region
coordinates so any chunk independently asks "does a road cross me."

The general pattern for anything spanning chunks, from Better Caves: fix a max radius `R` in chunks,
have every chunk iterate candidate origins in `[-R, +R]²`, seed RNG **purely from `(worldSeed,
originChunk)`**, run full geometry but write only blocks inside the current chunk. Cost is `(2R+1)²`
re-simulations, so the reject case must early-out cheaply.

**Documented fallback:** short spurs radiating from sites, which stay chunk-local. Worth far more
than nothing, and much easier. Ship that rather than a half-working network that stalls chunk
generation.

---

## M4 Integration

### PGM-201 MC3DPrint dimlet: biome carrier for RFTools dimensions

**Lands in the mc3dprint repo, not this one.** Independent and shippable on its own.

A new `DimletType` is impossible without forking RFTools (`DimletType` is a Java enum switched on
exhaustively, and the advertised `IDimletConfigurationManager` API is not implemented). Use the
**BIOME dimlet as the carrier**: register a biome, attach the structure placer via a biome modifier
scoped to **that biome only**, and declare it `"rarity": "uncommon"` in a dimlet package.

Structurally null-safe: needs no RFTools classes at all. Without RFTools the biome is registered but
nothing selects it. A `ModList` gate is wanted for cosmetics only (JEI, guidebook).

**One seam:** dimlet packages load from `config/rftoolsdim/<file>` listed in RFTools' server config
`dimlets.dimletPackages`, and a mod cannot append to another mod's config list. Requires one
pack-side config line. Document it.

### PGM-202 Theming layer, with an off switch

Rolls a theme per world biasing palette, archetype weights, role mix, and synthesizer form
preference. A **weighting layer, never a hard constraint**, so nothing becomes unreachable.

**The off switch is a requirement, not a nicety.** Chaotic unthemed worlds are a legitimate thing to
want.

Last engine work, because it is a weighting pass over content that has to exist first.

### PGM-203 Config surface, datapack hooks, and player docs

Consolidation pass. Pull scattered tunables into one commented surface. Datapack-override paths for
structure sets, loot tables, decay substitution tables, theme definitions, and metadata manifests.

Player docs must cover the ungenerated-chunks caveat prominently (D9), the MC3DPrint dependency, and
that RFTools Dimensions is optional and needs no setup.

---

## Dependency order

```
PGM-185 ─→ PGM-187 ─→ PGM-188 ─→ PGM-189 ─→ PGM-193 ─┬─→ PGM-194
                  └─→ PGM-190 ──────────────┬────────┼─→ PGM-195
                                            │        └─→ PGM-196
PGM-184 ─→ PGM-191, PGM-192                 │
                                  PGM-197 ←─┘
                                     ↓
                        PGM-198, PGM-199 ─→ PGM-200
                                     ↓
                              PGM-202, PGM-203
```

PGM-201 is independent of everything and can ship at any time.

PGM-218 (state attachment) and PGM-219 (testing baseline) sit in M1 and are not blocked by anything
except the bootstrap. PGM-220 (debug harness) sits in M2 but is worth pulling forward; it pays for
itself as soon as there are two generators to tell apart.
