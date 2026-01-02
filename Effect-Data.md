Effect data is used in both Overlays and shader chapter card element rendering.
It is just how I load shaders that are input from yaml data, including processing shader parameters of many types

> [!NOTE]
> In other pages, when I reference Effect Data in example yaml data, values will be written as `<ED>` for simplicity

# Basic Values

There are a lot of options here, and it would be redundant to write them out multiple times.
Here's a reference yaml for `TitleTextEffect` including all of the options to be messed around with.

```yaml
HamburgerHelperMetadata:
  ChapterPanelCustomization:
    TitleTextEffect:
      EffectPath: "Effects/HamburgerHelper/StaticColor"
      TextRenderOutline: false
      TextOutlineColor: "ffffff"
      TextRenderToRenderTarget: false
      TextOffsetOutline: false
      TimeMultiplier: 1
```

## EffectPath

Path to your effect, starting from the root path of your mod's folder (the same folder that contains your map's `everest.yaml`, or base Maps folder)

ex.
`EffectPath: "Effects/YourMod/YourEffect"`

## TimeMultiplier

For shaders that use Time as a parameter, Time is multiplied by this value to make effects run faster or slower

ex.
`TimeMultiplier: 2`

## TextRenderOutline

> [!IMPORTANT]
> This value is only used for specific `ChapterPanelCustomization` layers that draw shaders to text.
> Requires EffectData to be rendered for this to have any effect

Whether or not the text should have an outline

ex.
`TextRenderOutline: true`

## TextOutlineColor 

> [!IMPORTANT]
> This value is only used for specific `ChapterPanelCustomization` layers that draw shaders to text.
> Requires EffectData to be rendered for this to have any effect

If the text has an outline, the color to use for that outline

ex.
`TextOutlineColor: "ffffff"`

## TextRenderToRenderTarget

> [!IMPORTANT]
> This value is only used for specific `ChapterPanelCustomization` layers that draw shaders to text.
> Requires EffectData to be rendered for this to have any effect

> [!WARNING]
> This can have performance issues when used for many text layers at once
> This can also have rendering issues on specific strange monitor resolutions, although somewhat rare

Whether or not the text should be drawn to a RenderTarget, used mainly for shader effects that look best spanned across multiple letters

ex.
`TextRenderToRenderTarget: false`

## TextOffsetOutline

> [!IMPORTANT]
> This value is only used for specific `ChapterPanelCustomization` layers that draw shaders to text.
> Requires EffectData to be rendered for this to have any effect

When using shaders setup through the basic FrostHelper shader template (using a vertex shader and such), the rendering will be offset in a weird way
This will correct the position of the outline by this same offset, in an attempt to realign the text and outline

ex.
`TextOffsetOutline: true`

# Effect Parameters

