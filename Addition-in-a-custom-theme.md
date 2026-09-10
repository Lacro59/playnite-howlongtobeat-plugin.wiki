You can see a example with [https://github.com/Lacro59/playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

# Differents resources disponible with _[PluginSettings](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#plugin-settings)_

The _SourceName_ for the plugin is **HowLongToBeat**

### Plugin settings

| CustomOption                   | Type                   | Default       | Description                                                                 |
| ------------------------------ | ---------------------- | ------------- | --------------------------------------------------------------------------- |
| EnableIntegrationButton        | bool                   | false         | Enables the theme `PluginButton`. The control stays visible even without game data (click opens search). To hide when empty, bind the host to `HasData` (see Button section). |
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

| CustomOption                   | Type            | Default       | Description                                                                 |
| ------------------------------ | --------------- | ------------- | --------------------------------------------------------------------------- |
| HasData                        | bool            | false         | Indicates if the selected game has HowLongToBeat data. Use to hide theme hosts that should not show without data (e.g. wrap `PluginButton`). |
| HasDataEmpty                   | bool            | true          | Indicates if the game has data without data.                                |
| MainStory                      | long            | 0             |                                                                             |
| MainStoryFormat                | string          | string.Empty  | ex: 02h 03m (format Playnite)                                               |
| MainExtra                      | long            | 0             |                                                                             |
| MainExtraFormat                | string          | string.Empty  | ex: 02h 03m (format Playnite)                                               |
| Completionist                  | long            | 0             |                                                                             |
| CompletionistFormat            | string          | string.Empty  | ex: 02h 03m (format Playnite)                                               |
| Solo                           | long            | 0             |                                                                             |
| SoloFormat                     | string          | string.Empty  | ex: 02h 03m (format Playnite)                                               |
| CoOp                           | long            | 0             |                                                                             |
| CoOpFormat                     | string          | string.Empty  | ex: 02h 03m (format Playnite)                                               |
| Vs                             | long            | 0             |                                                                             |
| VsFormat                       | string          | string.Empty  | ex: 02h 03m (format Playnite)                                               |
| TimeToBeat                     | long            | 0             |                                                                             |
| TimeToBeatFormat               | string          | string.Empty  | ex: 02h 03m (format Playnite)                                               |

# Integration of plugin elements with [ContentControl](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#theme-integration)

## Visibility

### Visibility according to the presence of the plugin

```xml
<StackPanel Visibility="{PluginStatus Plugin=<PluginId>, Status=Installed}">
</StackPanel>
```

### Visibility depending the element visibility parameter in plugin settings

If the item is not enabled in the plugin settings, it is collapsed.

```xml
Visibility="{PluginSettings Plugin=HowLongToBeat, Path=EnableIntegrationButton, FallbackValue=Collapsed, Converter={StaticResource BooleanToVisibilityConverter}}"
```

### Visibility of time categories (Main / Extra / Completionist / Solo / Co-Op / Vs)

When a theme binds formatted times (`MainStoryFormat`, `MainExtraFormat`, `CompletionistFormat`, `SoloFormat`, `CoOpFormat`, `VsFormat`), also bind **Visibility** to the matching Appearance flag (`ShowMainTime`, `ShowExtraTime`, `ShowCompletionistTime`, `ShowSoloTime`, `ShowCoOpTime`, `ShowVsTime`). Otherwise the cells stay visible even when the user unticks those options in plugin settings.

```xml
<TextBlock Text="{PluginSettings Plugin=HowLongToBeat, Path=MainExtraFormat, FallbackValue='-'}"
           Visibility="{PluginSettings Plugin=HowLongToBeat, Path=ShowExtraTime, FallbackValue=Collapsed, Converter={StaticResource BooleanToVisibilityConverter}}" />
```

Same pattern for the other categories (`ShowMainTime` ↔ `MainStoryFormat`, `ShowCompletionistTime` ↔ `CompletionistFormat`, `ShowSoloTime` ↔ `SoloFormat`, `ShowCoOpTime` ↔ `CoOpFormat`, `ShowVsTime` ↔ `VsFormat`).

### Visibility according to the visibility of the element

```xml
<StackPanel Visibility="{Binding ElementName=<SourceName>_<ElementName>, Path=Visibility}">
</StackPanel>
```

## Plugin elements

### Button (`HowLongToBeat_PluginButton`)

Requires `EnableIntegrationButton` in plugin settings.

```xml
<ContentControl x:Name="HowLongToBeat_PluginButton" />
```

![PluginButton](https://i.imgur.com/PZlfjeb.png)

#### Behaviour (no data vs has data)

| Situation                                                              | What the control does                                                                                                              |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Integration enabled, **no** HLTB data for the selected game            | The button stays **visible**. Click opens the **search / add data** flow (`AddData`), then the game view if the user picks a match. |
| Integration enabled, game **has** HLTB data                            | The button stays **visible**. Click opens the HowLongToBeat game window.                                                           |
| Integration disabled (`EnableIntegrationButton` = false)               | The control does not activate (collapsed by the plugin).                                                                           |

The control uses `AlwaysShow`: it does **not** collapse itself when `HasData` is false. That is intentional so users can add data from the theme button.

#### Hide the button when the game has no data (theme)

If your theme should **only** show the button when the selected game already has HowLongToBeat data, bind the host with `HasData`, as in [playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme):

```xml
<ContentControl x:Name="HowLongToBeat_PluginButton"
                Visibility="{PluginSettings Plugin=HowLongToBeat, Path=HasData, FallbackValue=Collapsed, Converter={StaticResource BooleanToVisibilityConverter}}" />
```

Notes:

- `HasData` is updated for the **currently selected** game only (`SetThemesResources`). Prefer this binding on game overview / details hosts, not on virtualized list item templates.
- With this binding, click-to-search when empty is unavailable (the host is collapsed). Use the plugin menus or User View to add data instead.
- You can combine with `EnableIntegrationButton` if you want both the settings toggle and the `HasData` gate (outer / inner visibility).

### Progress bar (`HowLongToBeat_PluginProgressBar`)

Requires `EnableIntegrationProgressBar` in plugin settings.

```xml
<ContentControl x:Name="HowLongToBeat_PluginProgressBar" />
```

Height is managed in plugin settings but you can define a `MinHeight` and `MaxHeight`.

![PluginProgressBar](https://i.imgur.com/j6OfXjW.jpg)

Without HLTB data for the selected game, the control collapses itself (`Content.Visibility`). Themes that wrap a title + bar should bind the wrapper to that visibility, for example:

```xml
<StackPanel Visibility="{PluginSettings Plugin=HowLongToBeat, Path=EnableIntegrationProgressBar, FallbackValue=Collapsed, Converter={StaticResource BooleanToVisibilityConverter}}">
    <StackPanel Visibility="{Binding ElementName=HowLongToBeat_PluginProgressBar, Path=Content.Visibility}">
        <TextBlock Text="{DynamicResource LOCHowLongToBeat}" Style="{DynamicResource BaseTextBlockStyle}" />
        <ContentControl x:Name="HowLongToBeat_PluginProgressBar" Height="50" />
    </StackPanel>
</StackPanel>
```

## Custom elements with plugin data

### ViewItem (supporting the different options in the plugin settings)

Requires `EnableIntegrationViewItem`. Collapses when the game has no displayable HLTB time (same visibility contract as the progress bar). Prefer wrapping list icons with `Content.Visibility` if the theme adds chrome around the control.

```xml
<ContentControl x:Name="HowLongToBeat_PluginViewItem" />
```

### Button (example)

```xml
<Button Name="PART_CustomHowLongToBeatButton">your custom template here</Button>
```
