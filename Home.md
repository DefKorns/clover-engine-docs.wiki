# Clover engine documentation

Reverse engineering notes on the console UI stack of the SNES Classic, NES Classic, Famicom Mini and the Shonen Jump
Famicom Mini: the supervisor `clover-mcp`, the engine `ReedPlayer-Clover`, the UI package formats and the Lua API.

Start with the [Reference](Reference); it links to every topic below.

## Pages

| Page | What it covers |
|---|---|
| [Reference](Reference) | The complete reference: architecture, supervisor, formats, components, Lua layer, subsystems. |
| [Supervisor](Supervisor) | clover-mcp: state machine, settings, game scan, splash and error screens. |
| [File formats](File-formats) | init.json, dependencies.json, nodes, textures, animation tracks, strings. |
| [Scene components](Scene-components) | The keys each component reads from a .scn file. |
| [Lua API](Lua-API) | Every Lua class and method, one page per class. |
| [Boot music](Boot-music) | How bgm_boot plays and how it can be silenced. |
| [Error C8](Error-C8) | What the C8 screen is and when it appears. |
| [Family differences](Family-differences) | SNES, NES and Shonen compared. |
| [Lua toolchain](Lua-toolchain) | Which LuaJIT reproduces the console bytecode. |
| [About](About) | Method, tools and confidence. |

## Reference sections

1. [Architecture](Reference#1-architecture)
2. [Firmware and families](Reference#2-firmware-and-families)
3. [Boot and process lifecycle](Reference#3-boot-and-process-lifecycle)
4. [The supervisor (clover-mcp)](Reference#4-the-supervisor-clover-mcp)
5. [The UI package: files and formats](Reference#5-the-ui-package-files-and-formats)
6. [Scene components](Reference#6-scene-components)
7. [The Lua layer](Reference#7-the-lua-layer)
8. [Subsystems](Reference#8-subsystems)
9. [Family differences at a glance](Reference#9-family-differences-at-a-glance)
10. [Method and confidence](Reference#10-method-and-confidence)
11. [Open questions](Reference#11-open-questions)
12. [Appendices](Reference#12-appendices)

## Lua API classes

[AnimatedImageResource](API-AnimatedImageResource) · [AnimatedSpriteComponent](API-AnimatedSpriteComponent) · [AnimatorComponent](API-AnimatorComponent) · [Application](API-Application) · [CRC64](API-CRC64) · [CameraCaptureResource](API-CameraCaptureResource) · [CameraComponent](API-CameraComponent) · [CameraDevice](API-CameraDevice) · [ClickableComponent](API-ClickableComponent) · [Component](API-Component) · [FileNameUtils](API-FileNameUtils) · [FileUtils](API-FileUtils) · [FontResource](API-FontResource) · [ImageResource](API-ImageResource) · [Input](API-Input) · [LabelComponent](API-LabelComponent) · [Localization](API-Localization) · [MeshComponent](API-MeshComponent) · [Object](API-Object) · [Player](API-Player) · [RawResource](API-RawResource) · [RenderTargetResource](API-RenderTargetResource) · [Resource](API-Resource) · [Scene](API-Scene) · [SceneAnimation](API-SceneAnimation) · [ScriptComponent](API-ScriptComponent) · [SoundComponent](API-SoundComponent) · [SoundListenerComponent](API-SoundListenerComponent) · [SoundResource](API-SoundResource) · [SpriteAnimationResource](API-SpriteAnimationResource) · [SpriteComponent](API-SpriteComponent) · [SpriteResource](API-SpriteResource) · [TextVariable](API-TextVariable) · [TextureComponent](API-TextureComponent) · [TextureResource](API-TextureResource) · [TilemapComponent](API-TilemapComponent) · [VideoComponent](API-VideoComponent) · [VisualComponent](API-VisualComponent) · [Volumes](API-Volumes) · [WorldNode](API-WorldNode)

## Sources

The notes are based on the stock firmware images of the three families (SNES Classic, NES Classic / Famicom Mini,
Shonen Jump Famicom Mini) and on the open-source release that Nintendo publishes for the consoles:
[Nintendo Open Source Software](https://support.nintendo.com/jp/oss/index.html) (the pages for the Super NES Classic
Edition, and for the NES Classic Edition and Nintendo Classic Mini Family Computer). From that release the notes use
the exact LuaJIT source the consoles ship (see [Lua toolchain](Lua-toolchain)) and the names and versions of
the bundled libraries.

## What this repository does not contain

No firmware, no binaries, no decompiled code or pseudocode, and no extracted game or UI assets. The engine and the
firmware belong to Nintendo. The notes describe formats, interfaces and behaviour, and cite function addresses of the
analysed builds as evidence.

## License

The notes and the data are licensed under [Creative Commons Attribution 4.0 International](https://github.com/DefKorns/clover-engine-docs/blob/main/LICENSE) (CC BY 4.0). The license covers only what is written here; it gives no rights over Nintendo's firmware or software.

Machine-readable API data: [`docs/lua-api.json`](https://github.com/DefKorns/clover-engine-docs/blob/main/docs/lua-api.json).
