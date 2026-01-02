For all overworld customization, everything here should be under the `OverworldCustomization` attribute

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
```

All texture paths here start from the `Overworld` atlas (`Graphics/Atlases/Overworld/`)

## CustomOverlayTexture

The purplesunset texture that renders in the overworld is actually called `overlay.png`.
This attribute can replace that texture with another.

The transition out of the map back into the overworld also renders this texture, so it may look off when transitioning back at times.
Keep this in mind when choosing your texture!

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomOverlayTexture: "yourmodname/pathto/texture"
```

## CustomVignetteTexture

The overworld renders a faint vignette texture at all times.
This attribute can replace that texture with another.

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomVignetteTexture: "yourmodname/pathto/texture"
```

# CustomSnow

This attribute section includes various features to modify the hires snow around many Celeste menus!

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomSnow:
```

## TexturePath

This attribute is used for the hires snow rendered specifically on scene transitions and the Celeste title card main menu.


wip ^^