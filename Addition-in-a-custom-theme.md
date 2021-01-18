In full screen application only the differents resources are available.

# Differents resources disponible with DynamicResource
| Name                                | Type            | Default       | Description                            |
| ----------------------------------- | --------------- | ------------- | -------------------------------------- |
| Htlb_HasData                        | bool            | false         | if have data                           |
| Htlb_MainStory                      | long            | 0             |                                        |
| Htlb_MainStoryFormat                | string          | string.Empty  | ex: 02h 03m (format Playnite)          |
| Htlb_MainExtra                      | long            | 0             |                                        |
| Htlb_MainExtraFormat                | string          | string.Empty  | ex: 02h 03m (format Playnite)          |
| Htlb_Completionist                  | long            | 0             |                                        |
| Htlb_CompletionistFormat            | string          | string.Empty  | ex: 02h 03m (format Playnite)          |
| Htlb_Solo                           | long            | 0             |                                        |
| Htlb_SoloFormat                     | string          | string.Empty  | ex: 02h 03m (format Playnite)          |
| Htlb_CoOp                           | long            | 0             |                                        |
| Htlb_CoOpFormat                     | string          | string.Empty  | ex: 02h 03m (format Playnite)          |
| Htlb_Vs                             | long            | 0             |                                        |
| Htlb_VsFormat                       | string          | string.Empty  | ex: 02h 03m (format Playnite)          |
| Htlb_TimeToBeat                     | long            | 0             |                                        |
| Htlb_TimeToBeatFormat               | string          | string.Empty  | ex: 02h 03m (format Playnite)          |
| Htlb_EnableIntegrationInCustomTheme | bool            | false         | if custom theme integration is actived |
| Htlb_ColorFirst                     | SolidColorBrush | DarkCyan      | configured color for ProgressBar       |
| Htlb_ColorSecond                    | SolidColorBrush | RoyalBlue     | configured color for ProgressBar       |
| Htlb_ColorThird                     | SolidColorBrush | ForestGreen   | configured color for ProgressBar       |
| Htlb_ColorFirstMulti                | SolidColorBrush | DarkCyan      | configured color for ProgressBar       |
| Htlb_ColorSecondMulti               | SolidColorBrush | RoyalBlue     | configured color for ProgressBar       |
| Htlb_ColorThirdMulti                | SolidColorBrush | ForestGreen   | configured color for ProgressBar       |
 

# Code integration example with options "Custom theme integration"

## Show a element if there is data
```
<StackPanel Tag="{DynamicResource Htlb_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Control.Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Control.Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a element if the plugin is actived
```
<StackPanel Tag="{DynamicResource Htlb_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Control.Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Control.Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a element if there is data and the plugin is actived
```
<StackPanel Tag="{DynamicResource Htlb_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Control.Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Control.Visibility" Value="Collapsed" />
                </DataTrigger>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Control.Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a button that open plugin view
```
<StackPanel Name="PART_HltbButtonWithJustIcon" With="optional" Height="optional" />
```
![](https://i.imgur.com/PZlfjeb.png)

## Create a custom button what open plugin view
```
<Button Name="PART_HltbCustomButton">your custom template here</Button>
```

## Show a progress bar
```
<StackPanel Name="PART_hltbProgressBar" With="optional" Height="optional" />
```
![](https://i.imgur.com/j6OfXjW.jpg)