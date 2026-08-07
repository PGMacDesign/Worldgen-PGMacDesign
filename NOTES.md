# Notes

Running notes and parking lot for this project.

## Parking lot

### MC3DPrint blueprints as worldgen content

**Idea:** invert the MC3DPrint printing flow so its blueprint library doubles as a
source of procedurally-placed structures in generated worlds. Instead of a player
spending Filament Units to print a build, worldgen places blueprints directly into
RFTools dimensions as points of interest.

**Why it is worth doing:** the hard part of "worlds full of things to find" is not
placement logic, it is content supply. Hand-authoring enough structures to keep
procedural worlds feeling fresh does not scale. MC3DPrint already solves supply:

- It has a Structure Scanner that captures any build with block states and
  connections intact, so producing a new blueprint costs a scan rather than a
  hand-written NBT or template file.
- It ships a browsable blueprint gallery.
- It accepts community blueprint submissions through a web form with no GitHub
  account or coding required, so the library grows without maintainer effort.

A worldgen consumer of that library inherits every one of those properties. Each
new community submission becomes something that can show up in a generated world.

**Repos:**

- MC3DPrint: Forge 1.20.1 and NeoForge 1.21.1+, MIT, https://mc3dprint.dev
- This project targets RFTools Dimensions 1.20 branch (Minecraft 1.20.1, Forge)

**Open questions:**

- Which side owns the integration: an RFTools-facing addon that reads MC3DPrint
  blueprints, or an MC3DPrint feature that exposes blueprints to any worldgen
  consumer? The second is more reusable and does not couple MC3DPrint to RFTools.
- Blueprint format: is it directly placeable during worldgen, or does it need a
  conversion step to something the chunk generator can stamp cheaply?
- Placement metadata. Blueprints authored for player printing carry no worldgen
  hints. Structures need at minimum: terrain fit (surface, buried, floating,
  submerged), size class, rarity weight, and biome or theme affinity. This
  probably has to be added, either as optional blueprint fields or as a separate
  side-car placement manifest.
- Ruin and decay pass. Pristine player builds will read as out of place in a
  procedurally generated world. Some randomized weathering, partial collapse, and
  overgrowth treatment is likely needed to make them feel discovered rather than
  pasted.
- Loot. Blueprints have no containers with loot tables. Either post-process
  chests after placement or add loot-marker support to the blueprint format.
- Version split. MC3DPrint supports both Forge 1.20.1 and NeoForge 1.21.1+.
  RFTools Dimensions has a 1.20.1 Forge line and a separate 1.21.1 NeoForge line.
  Pick a target before building anything.
