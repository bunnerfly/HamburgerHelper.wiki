For all overworld customization, everything here should be under the `OverworldCustomization` attribute

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
```

All texture paths here start from the `Overworld` atlas (`Graphics/Atlases/Overworld/`)

For a blank texture in any field, you can use `hamburger/blank`

# Base Attributes

These attributes go directly under the base OverworldCustomization customization section, and aren't under a subcategory

## CustomOverlayTexture

The purplesunset texture that renders in the overworld is actually called `overlay.png`.
This attribute can replace that texture with another.

The transition out of the map back into the overworld also renders this texture, so it may look off when transitioning back at times.
Keep this in mind when choosing your texture!

Default path: `overlay`

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomOverlayTexture: "yourmodname/pathto/texture"
```

## CustomVignetteTexture

The overworld renders a faint vignette texture at all times.
This attribute can replace that texture with another.

Default path: `vignette`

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
Default path: `snow`

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomSnow:
      TexturePath: "yourmodname/pathto/texture"
```

## OverworldTexturePaths

This attribute is used to provide one or more sprites to the hires snow that renders on the overworld.
Default path: `snow`

Recommended texture size is 256x256, even if you don't use all of the space.

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomSnow:
      OverworldTexturePaths: 
        - "yourmodname/pathto/texture"
        - "yourmodname/pathto/texture2"
```

## OverworldSnowSize

This attribute is used to make the overworld snow particles larger or smaller.
Default value: `1`


```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    CustomSnow:
      OverworldSnowSize: 2
```