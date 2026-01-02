To use any of the metadata customization in Hamburger Helper, you need to setup a `{mapname}.meta.yaml` file.

This is the same file you typically use for metadata with other mods and Everest. You can find more info about meta.yaml files on the [Everest Wiki](https://github.com/EverestAPI/Resources/wiki/Map-Metadata)

In the case of Hamburger Helper, the important thing is to make sure all of your Hamburger Helper specific metadata is under the HamburgerHelperMetadata attribute in your meta.yaml file

```yaml
HamburgerHelperMetadata:
  OverworldCustomization:
    ThisDataIsntReal: "Example"
  ChapterPanelCustomization:
    ThisDataIsntReal: "Example"
      - Name: "Example"
        Value: 23
```

Once you have the main attribute set up, you can find more information on specific attributes in these other pages:
- [Overworld Customization](Overworld-Customization)
- [Chapter Panel Customization](Chapter-Panel-Customization)
