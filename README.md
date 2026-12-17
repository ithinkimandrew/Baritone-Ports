<div align="center">

# Baritone Ports — `IThinkImBaritone`

**Unofficial port of [cabaletta/baritone](https://github.com/cabaletta/baritone) from Minecraft `26.3` to Minecraft `26.4` (Fabric)**

[![Minecraft](https://img.shields.io/badge/Minecraft-26.4-2e7d32?style=for-the-badge&logo=minecraft&logoColor=white)](https://www.minecraft.net/)
[![Mod Loader](https://img.shields.io/badge/Loader-Fabric_%E2%89%A50.20.0-dbb671?style=for-the-badge&logo=fabric&logoColor=black)](https://fabricmc.net/)
[![Java](https://img.shields.io/badge/Java-25-ed8b00?style=for-the-badge&logo=openjdk&logoColor=white)](https://adoptium.net/)
[![License](https://img.shields.io/badge/License-LGPL--3.0-blue?style=for-the-badge)](baritone/LICENSE)
[![Hybrid Analysis](https://img.shields.io/badge/Hybrid_Analysis-Verified-00b894?style=for-the-badge&logo=virustotal&logoColor=white)](https://hybrid-analysis.com/sample/94c208d147b80659ed5140a8510093920cf37985ecfb984be76db5faf5201323)

</div>

---

## 📦 Download & Verification

| Property | Value |
| :--- | :--- |
| **Jar File** | [`IThinkImBaritone-fabric-26.4.jar`](IThinkImBaritone-fabric-26.4.jar) |
| **Mod Name** | `IThinkImBaritone` |
| **Mod ID** | `baritone` |
| **Version** | `1.21.0` |
| **Minecraft** | `~26.4` |
| **Fabric Loader** | `>=0.20.0` (built against `0.20.1`) |
| **SHA-256** | `94c208d147b80659ed5140a8510093920cf37985ecfb984be76db5faf5201323` |
| **Hybrid Analysis** | [View Scan Report](https://hybrid-analysis.com/sample/94c208d147b80659ed5140a8510093920cf37985ecfb984be76db5faf5201323) |

> **Installation:** Drop [`IThinkImBaritone-fabric-26.4.jar`](IThinkImBaritone-fabric-26.4.jar) into your Fabric `mods/` directory.

---

## 🔧 26.3 → 26.4 Porting Changes

### 1. Build & Fabric Metadata
- [`baritone/gradle.properties`](baritone/gradle.properties): Configured `available_loaders=fabric`, `archives_base_name=IThinkImBaritone`, `minecraft_version=26.4`, `fabric_version=0.20.1`, and `mod_version=1.21.0`.
- [`baritone/fabric/src/main/resources/fabric.mod.json`](baritone/fabric/src/main/resources/fabric.mod.json): Updated mod display name to `IThinkImBaritone`, `fabricloader` to `>=0.20.0`, and `minecraft` to `~26.4`.

### 2. World & Level Constructors
- [`BlockOptionalMeta.java`](baritone/src/api/java/baritone/api/utils/BlockOptionalMeta.java): Updated `ServerLevelStub` constructor to match Minecraft 26.4's 8-parameter `ServerLevel` constructor.
- [`WorldSchematic.java`](baritone/src/schematica_api/java/fi/dy/masa/litematica/world/WorldSchematic.java): Updated `WorldSchematic` constructor to match 26.4's 6-parameter `Level` constructor.

### 3. Rendering & Reverse-Z Depth
- [`IRenderPipelines.java`](baritone/src/main/java/baritone/utils/accessor/IRenderPipelines.java) & [`MixinRenderPipelines.java`](baritone/src/launch/java/baritone/launch/mixins/MixinRenderPipelines.java): Updated `RenderPipeline` back to `com.mojang.blaze3d.pipeline.RenderPipeline` and `RenderPipelines` to `net.minecraft.client.renderer.pipeline.RenderPipelines`; removed `LINES_SNIPPET` and `register(...)` (`PipelineCache.get` compiles pipelines on demand).
- [`IRenderer.java`](baritone/src/main/java/baritone/utils/IRenderer.java):
  - Built `BARITONE_LINES_SNIPPET` from `MATRICES_FOG_SNIPPET` (`core/rendertype_lines`).
  - Switched `RenderSetup.builder(...)` to `RenderSetup.nonOitBuilder(...)`.
  - Updated depth compare from `CompareOp.LESS_THAN_OR_EQUAL` to `CompareOp.GREATER_THAN_OR_EQUAL` for 26.4's reverse-Z depth buffer.
  - Passed `RenderPassLayouts.COLOR_DEPTH` to `CommandEncoder.createRenderPass(...)`.

### 4. Fluids & Blocks
- [`MovementHelper.java`](baritone/src/main/java/baritone/pathing/movement/MovementHelper.java):
  - Replaced removed `Fluids.FLOWING_WATER` / `Fluids.FLOWING_LAVA` references with `Fluids.WATER` / `Fluids.LAVA` and `!upState.getFluidState().isSource()`.
  - Updated `FrostedIceBlock.meltsInto()` to call the instance method on `(FrostedIceBlock) Blocks.FROSTED_ICE`.

### 5. GUI & Mouse Input
- [`GuiClick.java`](baritone/src/main/java/baritone/utils/GuiClick.java):
  - Updated `extractRenderState` and `extractBackground` overrides to match 26.4's single-argument `GuiGraphicsExtractor` signature.
  - Replaced private `MouseHandler.xpos()` / `ypos()` calls with `getScaledXPos(Window)` / `getScaledYPos(Window)`.

### 6. Mixins (Bytecode-Audited Against 26.4)
- [`MixinWorldRenderer.java`](baritone/src/launch/java/baritone/launch/mixins/MixinWorldRenderer.java): Updated `onStartHand` parameters to match 26.4's 5-parameter `LevelRenderer.render(...)`.
- [`MixinCommandSuggestionHelper.java`](baritone/src/launch/java/baritone/launch/mixins/MixinCommandSuggestionHelper.java): Updated `@Shadow currentParse` to `SuggestionBox.Result` and `commandUsage` to `List<FormattedCharSequence>`.
- [`MixinEntity.java`](baritone/src/launch/java/baritone/launch/mixins/MixinEntity.java): Updated `allowSwimStart` redirect in `Entity.updateSwimming()` from `isUnderWater()` to `isEyeInFluid(TagKey<Fluid>)`.

### 7. Block Breaking & Movement Input
- [`BlockBreakHelper.java`](baritone/src/main/java/baritone/utils/BlockBreakHelper.java): Sent `ServerboundPunchPacket.INSTANCE` after `swing(...)` (since `LocalPlayer.swing(..., false)` in 26.4 no longer sends a swing packet), used the held item's `getAttackAnimation()`, and reset `destroyDelay` on first-tick block breaks.
- [`PlayerMovementInput.java`](baritone/src/main/java/baritone/utils/PlayerMovementInput.java): Normalized `moveVector` (`new Vec2(leftImpulse, forwardImpulse).normalized()`) to match vanilla 26.4 `KeyboardInput.tick()`.

### 8. Whole-Tree / Whole-Vein Mining (`mineWholeTreeVein`)
- [`Settings.java`](baritone/src/api/java/baritone/api/Settings.java): Added `mineWholeTreeVein` (default `false`, enable via `#set mineWholeTreeVein true`).
- [`MineProcess.java`](baritone/src/main/java/baritone/process/MineProcess.java): Added 26-connected BFS `activeVein` locking (capped at 256 blocks) so Baritone finishes an entire connected tree or ore vein before moving to the next target.

---

## ✅ Verification

- **Compile:** `:compileApiJava`, `:compileSchematica_apiJava`, `:compileJava`, and `:compileLaunchJava` all pass against Minecraft `26.4` on Java 25.
- **Unit Tests:** `:test` passes.
- **Bytecode Audit:** All 24 Mixins in `mixins.baritone.json` verified against `minecraft-26.4-fabric-merged+fixed-official.jar` via `javap`.
- **Packaging:** Remapped Fabric jar built via `:fabric:remapJar`.
