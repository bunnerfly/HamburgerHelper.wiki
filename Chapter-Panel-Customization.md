For all chapter panel customization, everything here should be under the `ChapterPanelCustomization` attribute

```yaml
HamburgerHelperMetadata:
  ChapterPanelCustomization:
```

All texture paths here start from the `Gui` atlas unless otherwise specified (`Graphics/Atlases/Gui/`)

For a blank texture in any field, you can use `hamburger/blank`

# Custom Colors

This attribute section has various settings to make simple color changes to otherwise unmodifiable UI elements
The attributes here have generally the same types of values, one for color (hex code) and one for alpha)

The code for this section was written by aonkeeper4, and ported here with their permission.
If you find a use in this for you map, feel free to give them a big thanks if you see them around!

```yaml
HamburgerHelperMetadata:
  ChapterPanelCustomization:
    CustomColors:
      OptionLabelColor: "ffffff"
      OptionLabelAlpha: 0.8
```

The attributes here are:
- `OptionLabelColor: "ffffff"`
- `OptionLabelAlpha: 0.8`
- `PlayOptionBgColor: "ffffff"`
- `PlayOptionBgAlpha: 1`
- `StartOptionBgColor: "ffffff"`
- `StartOptionBgAlpha: 1`
- `CheckpointOptionBgColor: "ffffff"`
- `CheckpointOptionBgAlpha: 1`

# Effect Data

Effect data is used in both Overlays and shader chapter card element rendering.
It is just how I choose to store all of the data such as parameters

# Overlays

Overlays are extra layers you can render around the chapter card in various places, with options to only render under specific conditions or be anchored to a specific point

The code for this section was written by aonkeeper4, and ported here with their permission.
If you find a use in this for you map, feel free to give them a big thanks if you see them around!

```yaml
HamburgerHelperMetadata:
  ChapterPanelCustomization:
    Overlays:
      - Texture: "yourmodname/pathto/texture"
        Color: "ffffff"
        Condition: Clear
        Anchor: Card
        RenderEffect: XXXX
      - Texture: "yourmodname/pathto/texture2"
        Color: "ffffff"
        Condition: Silver
        Anchor: Card
        RenderEffect: XXXX
```

wip ^^ write this section later

# Shader Chapter Card Elements

wip ^^