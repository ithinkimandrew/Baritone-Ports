# Baritone Ports — IThinkImBaritone (Minecraft 26.4 Fabric)

A port of [cabaletta/baritone](https://github.com/cabaletta/baritone) from **Minecraft 26.3** to **Minecraft 26.4** for **Fabric**, packaged as **IThinkImBaritone**.

## Download / Mod Jar

- **[IThinkImBaritone-fabric-26.4.jar](IThinkImBaritone-fabric-26.4.jar)**
  - **Mod Name:** `IThinkImBaritone`
  - **Mod ID:** `baritone`
  - **Minecraft:** `~26.4`
  - **Fabric Loader:** `>=0.20.0` (built against `0.20.1`)
  - **Java:** `25`

Drop `IThinkImBaritone-fabric-26.4.jar` into your Fabric `mods/` folder.

---

## What Was Changed (26.3 → 26.4)

### Build & Mod Metadata
- [`baritone/gradle.properties`](baritone/gradle.properties): Configured `available_loaders=fabric`, `archives_base_name=IThinkImBaritone`, `minecraft_version=26.4`, `fabric_version=0.20.1`, and `mod_version=1.21.0`.
- [`baritone/fabric/src/main/resources/fabric.mod.json`](baritone/fabric/src/main/resources/fabric.mod.json): Updated mod display name to `IThinkImBaritone`, `fabricloader` to `>=0.20.0`, and `minecraft` to `~26.4`.

### World & Level Constructors
- [`BlockOptionalMeta.java`](baritone/src/api/java/baritone/api/utils/BlockOptionalMeta.java): Updated `ServerLevelStub` constructor to match Minecraft 26.4's 8-parameter `ServerLevel` constructor.
- [`WorldSchematic.java`](baritone/src/schematica_api/java/fi/dy/masa/litematica/world/WorldSchematic.java): Updated `WorldSchematic` constructor to match 26.4's 6-parameter `Level` constructor.

### Rendering & Reverse-Z Depth
- [`IRenderPipelines.java`](baritone/src/main/java/baritone/utils/accessor/IRenderPipelines.java) & [`MixinRenderPipelines.java`](baritone/src/launch/java/baritone/launch/mixins/MixinRenderPipelines.java): Updated `RenderPipeline` back to `com.mojang.blaze3d.pipeline.RenderPipeline` and `RenderPipelines` to `net.minecraft.client.renderer.pipeline.RenderPipelines`; removed `LINES_SNIPPET` and `register(...)` (removed in 26.4; `PipelineCache.get` compiles pipelines on demand).
- [`IRenderer.java`](baritone/src/main/java/baritone/utils/IRenderer.java):
  - Built `BARITONE_LINES_SNIPPET` from `MATRICES_FOG_SNIPPET` (`core/rendertype_lines`).
  - Switched `RenderSetup.builder(...)` to `RenderSetup.nonOitBuilder(...)`.
  - Updated depth compare from `CompareOp.LESS_THAN_OR_EQUAL` to `CompareOp.GREATER_THAN_OR_EQUAL` for 26.4's reverse-Z depth buffer.
  - Passed `RenderPassLayouts.COLOR_DEPTH` to `CommandEncoder.createRenderPass(...)`.

### Fluids & Blocks
- [`MovementHelper.java`](baritone/src/main/java/baritone/pathing/movement/MovementHelper.java):
  - Replaced removed `Fluids.FLOWING_WATER` / `Fluids.FLOWING_LAVA` references with `Fluids.WATER` / `Fluids.LAVA` and `!upState.getFluidState().isSource()`.
  - Updated `FrostedIceBlock.meltsInto()` to call the instance method on `(FrostedIceBlock) Blocks.FROSTED_ICE`.

### GUI & Mouse Input
- [`GuiClick.java`](baritone/src/main/java/baritone/utils/GuiClick.java):
  - Updated `extractRenderState` and `extractBackground` overrides to match 26.4's single-argument `GuiGraphicsExtractor` signature.
  - Replaced private `MouseHandler.xpos()` / `ypos()` calls with `getScaledXPos(Window)` / `getScaledYPos(Window)`.

### Mixins (Bytecode-Audited Against 26.4)
- [`MixinWorldRenderer.java`](baritone/src/launch/java/baritone/launch/mixins/MixinWorldRenderer.java): Updated `onStartHand` parameters to match 26.4's 5-parameter `LevelRenderer.render(...)`.
- [`MixinCommandSuggestionHelper.java`](baritone/src/launch/java/baritone/launch/mixins/MixinCommandSuggestionHelper.java): Updated `@Shadow currentParse` to `SuggestionBox.Result` and `commandUsage` to `List<FormattedCharSequence>`.
- [`MixinEntity.java`](baritone/src/launch/java/baritone/launch/mixins/MixinEntity.java): Updated `allowSwimStart` redirect in `Entity.updateSwimming()` from `isUnderWater()` to `isEyeInFluid(TagKey<Fluid>)`.

---

## Verification

- Compiled all source sets (`:compileApiJava`, `:compileSchematica_apiJava`, `:compileJava`, `:compileLaunchJava`) against Minecraft `26.4` using Java 25.
- Ran unit tests (`:test`) — all passing.
- Audited all 24 Mixins in `mixins.baritone.json` against `minecraft-26.4-fabric-merged+fixed-official.jar` bytecode via `javap`.
- Built and verified the remapped Fabric jar (`:fabric:remapJar`).
