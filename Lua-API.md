Lua API

# Lua API reference

Every class and method the engine exposes to Lua: 40 classes, 436 methods across the SNES, NES and Shonen engines. One page per class; each lists the signature, the families that bind the method and the binding address.

| Class | Methods | S | N | J | Kind |
|---|---|---|---|---|---|
| [AnimatedImageResource](API-AnimatedImageResource) | 1 | 0 | 0 | 1 | instance |
| [AnimatedSpriteComponent](API-AnimatedSpriteComponent) | 16 | 16 | 16 | 16 | instance |
| [AnimatorComponent](API-AnimatorComponent) | 22 | 22 | 22 | 22 | instance |
| [Application](API-Application) | 18 | 13 | 10 | 18 | static |
| [CRC64](API-CRC64) | 1 | 1 | 1 | 1 | static |
| [CameraCaptureResource](API-CameraCaptureResource) | 2 | 0 | 2 | 0 | instance |
| [CameraComponent](API-CameraComponent) | 21 | 17 | 17 | 19 | instance |
| [CameraDevice](API-CameraDevice) | 7 | 0 | 7 | 0 | instance |
| [ClickableComponent](API-ClickableComponent) | 23 | 23 | 23 | 23 | instance |
| [Component](API-Component) | 8 | 8 | 8 | 8 | instance |
| [FileNameUtils](API-FileNameUtils) | 6 | 0 | 0 | 6 | instance |
| [FileUtils](API-FileUtils) | 17 | 17 | 10 | 17 | static |
| [FontResource](API-FontResource) | 3 | 3 | 3 | 3 | instance |
| [ImageResource](API-ImageResource) | 4 | 3 | 3 | 4 | instance |
| [Input](API-Input) | 8 | 7 | 7 | 8 | static |
| [LabelComponent](API-LabelComponent) | 36 | 36 | 36 | 36 | instance |
| [Localization](API-Localization) | 6 | 6 | 6 | 6 | static |
| [MeshComponent](API-MeshComponent) | 5 | 5 | 5 | 5 | instance |
| [Object](API-Object) | 2 | 2 | 2 | 2 | instance |
| [Player](API-Player) | 3 | 0 | 0 | 3 | instance |
| [RawResource](API-RawResource) | 1 | 1 | 1 | 1 | instance |
| [RenderTargetResource](API-RenderTargetResource) | 2 | 2 | 2 | 1 | instance |
| [Resource](API-Resource) | 2 | 2 | 2 | 2 | instance |
| [Scene](API-Scene) | 1 | 1 | 1 | 1 | instance |
| [SceneAnimation](API-SceneAnimation) | 1 | 1 | 1 | 1 | instance |
| [ScriptComponent](API-ScriptComponent) | 1 | 1 | 1 | 1 | instance |
| [SoundComponent](API-SoundComponent) | 36 | 36 | 35 | 36 | instance |
| [SoundListenerComponent](API-SoundListenerComponent) | 1 | 1 | 1 | 1 | instance |
| [SoundResource](API-SoundResource) | 3 | 3 | 3 | 3 | instance |
| [SpriteAnimationResource](API-SpriteAnimationResource) | 1 | 1 | 1 | 1 | instance |
| [SpriteComponent](API-SpriteComponent) | 11 | 11 | 11 | 11 | instance |
| [SpriteResource](API-SpriteResource) | 3 | 3 | 3 | 3 | instance |
| [TextVariable](API-TextVariable) | 3 | 3 | 3 | 3 | instance |
| [TextureComponent](API-TextureComponent) | 19 | 18 | 12 | 19 | instance |
| [TextureResource](API-TextureResource) | 2 | 2 | 2 | 1 | instance |
| [TilemapComponent](API-TilemapComponent) | 7 | 7 | 7 | 7 | instance |
| [VideoComponent](API-VideoComponent) | 18 | 0 | 18 | 0 | instance |
| [VisualComponent](API-VisualComponent) | 31 | 31 | 23 | 31 | instance |
| [Volumes](API-Volumes) | 8 | 0 | 0 | 8 | instance |
| [WorldNode](API-WorldNode) | 76 | 76 | 67 | 76 | instance |

## How to read the tables

- **Signature**: `Class:method(...)` is an instance method (colon call); `Class.method(...)` is a static function of a
  global table. Types come from the helper the binding uses to read an argument or push a result: `number`, `integer`,
  `boolean`, `string`, or a resource class. `any` means that helper was not classified. For NES-only methods the
  signature lists only the argument count, except the `VideoComponent` methods, whose bindings were read by hand.
- **Families**: S = SNES (EUR, USA, SHVC), N = NES and HVC, J = Shonen. A dash means the family does not bind the method.
- **Binding**: address of the binding function in the SNES EUR 2.0.14, NES 1.0.7 and Shonen 3.0.1 builds.
- **Summary**: derived from the method name (getters and setters only); "Not described (name only)" means nothing beyond the name is known. A **Note** was verified in the code or in the stock scripts.
- Parameter names are not in the binary: single-argument setters use the name after `set`, the others are `argN`.


Machine-readable data: [`../lua-api.json`](https://github.com/DefKorns/clover-engine-docs/blob/main/docs/lua-api.json).
