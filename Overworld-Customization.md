For all overworld customization, everything here should be under the `OverworldCustomization` attribute

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
```

File paths here start from the `Overworld` atlas

## CustomOverlayTexture

The purplesunset texture that renders in the overworld is actually called `overlay.png`.
This attribute can replace that texture with another.

The transition out of the map back into the overworld also renders this texture, so it may look off when transitioning back at times.
Keep this in mind when choosing your texture!

File path starts from `Graphics/Atlases/Overworld/`

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomOverlayTexture: "yourmodname/pathto/texture"
```

## CustomVignetteTexture

The overworld renders a faint vignette texture at all times.
This attribute can replace that texture with another.

File path starts from `Graphics/Atlases/Overworld/`

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomVignetteTexture: "yourmodname/pathto/texture"
```

## Custom Hires Snow

info !!