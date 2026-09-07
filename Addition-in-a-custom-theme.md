You can see a example with [https://github.com/Lacro59/playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

# Differents resources disponible with _[PluginSettings](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#plugin-settings)_

The _SourceName_ for the plugin is **HowLongToBeat**

### Plugin settings

| CustomOption                   | Type                   | Default       | Description                                                                 |
| ------------------------------ | ---------------------- | ------------- | --------------------------------------------------------------------------- |
| EnableIntegrationButton        | bool                   | false         | Parameters to display or not the plugin button.                             |
| EnableIntegrationViewItem      | bool                   | false         | Parameters to display or not a simple item games list.                      |
| EnableIntegrationProgressBar   | bool                   | false         | Parameters to display or not the plugin progress bar.                       |
| ShowMainTime                   | bool                   | true          | Show Main Story time (Appearance). Use for theme Visibility with `*Format`. |
| ShowExtraTime                  | bool                   | true          | Show Main Extra time (Appearance). Use for theme Visibility with `*Format`. |
| ShowCompletionistTime          | bool                   | true          | Show Completionist time (Appearance). Use for theme Visibility with `*Format`. |
| ShowSoloTime                   | bool                   | true          | Show Solo time (Appearance). Use for theme Visibility with `*Format`.       |
| ShowCoOpTime                   | bool                   | true          | Show Co-Op time (Appearance). Use for theme Visibility with `*Format`.      |
| ShowVsTime                     | bool                   | true          | Show Vs time (Appearance). Use for theme Visibility with `*Format`.         |
| ColorFirst                     | SolidColorBrush        | DarkCyan      | Configured color for ProgressBar.                                           |
| ColorSecond                    | SolidColorBrush        | RoyalBlue     | Configured color for ProgressBar.                                           |
| ColorThird                     | SolidColorBrush        | ForestGreen   | Configured color for ProgressBar.                                           |
| ColorFirstMulti                | SolidColorBrush        | DarkCyan      | Configured color for ProgressBar.                                           |
| ColorSecondMulti               | SolidColorBrush        | RoyalBlue     | Configured color for ProgressBar.                                           |
| ColorThirdMulti                | SolidColorBrush        | ForestGreen   | Configured color for ProgressBar.                                           |

### Plugin data for game selected

| CustomOption                   | Type            | Default       | Description                                         |
| ------------------------------ | --------------- | ------------- | --------------------------------------------------- |
| HasData                        | bool            | false         | Indicates if the game has data.                     |
| HasDataEmpty                   | bool            | true          | Indicates if the game has data without data.        |
| MainStory                      | long            | 0             |                                                     |
| MainStoryFormat                | string          | string.Empty  | ex: 02h 03m (format Playnite)                       |
| MainExtra                      | long            | 0             |                                                     |
| MainExtraFormat                | string          | string.Empty  | ex: 02h 03m (format Playnite)                       |
| Completionist                  | long            | 0             |                                                     |
| CompletionistFormat            | string          | string.Empty  | ex: 02h 03m (format Playnite)                       |
| Solo                           | long            | 0             |                                                     |
| SoloFormat                     | string          | string.Empty  | ex: 02h 03m (format Playnite)                       |
| CoOp                           | long            | 0             |                                                     |
| CoOpFormat                     | string          | string.Empty  | ex: 02h 03m (format Playnite)                       |
| Vs                             | long            | 0             |                                                     |
| VsFormat                       | string          | string.Empty  | ex: 02h 03m (format Playnite)                       |
| TimeToBeat                     | long            | 0             |                                                     |
| TimeToBeatFormat               | string          | string.Empty  | ex: 02h 03m (format Playnite)                       |

# Integration of plugin elements with [ContentControl](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#theme-integration)

## Visibility 

### Visibility according to the presence of the plugin

```
<StackPanel Visibility="{PluginStatus Plugin=<PluginId>, Status=Installed}">
</StackPanel>
```

### Visibility depending the element visibility parameter in plugin settings

If the item is not enabled in the plugin settings, it is collapsed.

```
Visibility="{PluginSettings Plugin=HowLongToBeat, Path=EnableIntegrationButton, FallbackValue=Collapsed, Converter={StaticResource BooleanToVisibilityConverter}}"
```

### Visibility of time categories (Main / Extra / Completionist / Solo / Co-Op / Vs)

When a theme binds formatted times (`MainStoryFormat`, `MainExtraFormat`, `CompletionistFormat`, `SoloFormat`, `CoOpFormat`, `VsFormat`), also bind **Visibility** to the matching Appearance flag (`ShowMainTime`, `ShowExtraTime`, `ShowCompletionistTime`, `ShowSoloTime`, `ShowCoOpTime`, `ShowVsTime`). Otherwise the cells stay visible even when the user unticks those options in plugin settings.

```
<TextBlock Text="{PluginSettings Plugin=HowLongToBeat, Path=MainExtraFormat, FallbackValue='-'}"
           Visibility="{PluginSettings Plugin=HowLongToBeat, Path=ShowExtraTime, FallbackValue=Collapsed, Converter={StaticResource BooleanToVisibilityConverter}}" />
```

Same pattern for the other categories (`ShowMainTime` ↔ `MainStoryFormat`, `ShowCompletionistTime` ↔ `CompletionistFormat`, `ShowSoloTime` ↔ `SoloFormat`, `ShowCoOpTime` ↔ `CoOpFormat`, `ShowVsTime` ↔ `VsFormat`).

### Visibility according to the visibility of the element

```
<StackPanel Visibility="{Binding ElementName=<SourceName>_<ElementName>, Path=Visibility}">
</StackPanel>
```

## Plugin elements

### Button (supporting the different options in the plugin settings)
```
<ContentControl x:Name="HowLongToBeat_PluginButton" />
```
![](https://i.imgur.com/PZlfjeb.png)

### Progress bar (supporting the different options in the plugin settings)
```
<ContentControl x:Name="HowLongToBeat_PluginProgressBar" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/j6OfXjW.jpg)

## Custom elements with plugin data

### ViewItem (supporting the different options in the plugin settings)
```
<ContentControl x:Name="HowLongToBeat_PluginViewItem" />
```

### Button (example)
```
<Button Name="PART_CustomHowLongToBeatButton">your custom template here</Button>
```