For all Overworld Customization, everything here should be under the HamburgerHelperMetadata OverworldCustomization attribute

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    ThisDataIsntReal: "Example"
```

File paths here start from the Overworld Atlas

## CustomOverlayTexture

The Purple Sunset texture that renders in the Overworld is actually called `overlay.png`.
This attribute replaces that texture with another.

The transition out of the map back into the Overworld also renders this texture, so it may look off when transitioning back at times.
Keep this in mind when choosing your texture!

File path starts from `Graphics/Atlases/Overworld/`

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomOverlayTexture: "yourmodname/pathto/texture"
```

## CustomVignetteTexture

The Overworld renders a vignette texture below things like the Chapter Panel.
This attribute replaces that texture with another.

File path starts from `Graphics/Atlases/Overworld/`

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomVignetteTexture: "yourmodname/pathto/texture"
```

## Custom Hires Snow

info !!