# Baritone Ports — IThinkImBaritone

A port of [cabaletta/baritone](https://github.com/cabaletta/baritone) from **Minecraft 26.3** to **Minecraft 26.4** for **Fabric**, packaged as **IThinkImBaritone**.

| Property | Value |
| :--- | :--- |
| **Download** | [`IThinkImBaritone-fabric-26.4.jar`](IThinkImBaritone-fabric-26.4.jar) |
| **Mod Name / ID** | `IThinkImBaritone` (`baritone`) |
| **Minecraft** | `~26.4` |
| **Fabric Loader** | `>=0.20.0` (built against `0.20.1`) |
| **Java** | `25` |

Drop `IThinkImBaritone-fabric-26.4.jar` into your Fabric `mods/` directory.

---

## Summary of Changes (26.3 -> 26.4)

| Area | Key Updates | Files |
| :--- | :--- | :--- |
| **Build & Metadata** | Configured Fabric loader `0.20.1`, MC `26.4`, and `IThinkImBaritone` naming | [`gradle.properties`](baritone/gradle.properties), [`fabric.mod.json`](baritone/fabric/src/main/resources/fabric.mod.json) |
| **World Constructors** | Updated `ServerLevelStub` (8-param) and `WorldSchematic` (6-param) signatures | [`BlockOptionalMeta.java`](baritone/src/api/java/baritone/api/utils/BlockOptionalMeta.java), [`WorldSchematic.java`](baritone/src/schematica_api/java/fi/dy/masa/litematica/world/WorldSchematic.java) |
| **Rendering & Depth** | Updated `RenderPipeline`/`RenderPipelines` packages, removed `LINES_SNIPPET`, switched to `RenderSetup.nonOitBuilder`, `CompareOp.GREATER_THAN_OR_EQUAL` (reverse-Z), and `RenderPassLayouts.COLOR_DEPTH` | [`IRenderPipelines.java`](baritone/src/main/java/baritone/utils/accessor/IRenderPipelines.java), [`MixinRenderPipelines.java`](baritone/src/launch/java/baritone/launch/mixins/MixinRenderPipelines.java), [`IRenderer.java`](baritone/src/main/java/baritone/utils/IRenderer.java) |
| **Fluids & Blocks** | Replaced `FLOWING_WATER`/`FLOWING_LAVA` with `Fluids.WATER`/`LAVA` + `isSource()` check; updated `FrostedIceBlock.meltsInto()` | [`MovementHelper.java`](baritone/src/main/java/baritone/pathing/movement/MovementHelper.java) |
| **GUI & Input** | Updated `extractRenderState`/`extractBackground` to `GuiGraphicsExtractor` and mouse coords to `getScaledXPos`/`YPos(Window)` | [`GuiClick.java`](baritone/src/main/java/baritone/utils/GuiClick.java) |
| **Mixins** | Updated `LevelRenderer.render` (5-param), `SuggestionBox.Result` shadows, and `Entity.updateSwimming()` fluid tag redirect | [`MixinWorldRenderer.java`](baritone/src/launch/java/baritone/launch/mixins/MixinWorldRenderer.java), [`MixinCommandSuggestionHelper.java`](baritone/src/launch/java/baritone/launch/mixins/MixinCommandSuggestionHelper.java), [`MixinEntity.java`](baritone/src/launch/java/baritone/launch/mixins/MixinEntity.java) |

---

## Verification

- **Compilation:** All source sets (`api`, `schematica_api`, `main`, `launch`) compiled against Minecraft `26.4` on Java `25`.
- **Tests:** `:test` passed.
- **Mixins:** All 24 mixins in `mixins.baritone.json` audited against `minecraft-26.4-fabric-merged+fixed-official.jar` via `javap`.
- **Packaging:** Remapped Fabric jar built via `:fabric:remapJar`.

### Block Breaking & Movement Input (26.4 Fixes)
- [`BlockBreakHelper.java`](baritone/src/main/java/baritone/utils/BlockBreakHelper.java): Sent `ServerboundPunchPacket.INSTANCE` after `swing(...)` (since `LocalPlayer.swing(..., false)` in 26.4 no longer sends a swing packet), used the held item's `getAttackAnimation()`, and reset `destroyDelay` on first-tick block breaks.
- [`PlayerMovementInput.java`](baritone/src/main/java/baritone/utils/PlayerMovementInput.java): Normalized `moveVector` (`new Vec2(leftImpulse, forwardImpulse).normalized()`) to match vanilla 26.4 `KeyboardInput.tick()`.
