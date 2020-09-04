# Differents resources disponible with DynamicResource
| Name                       | Type          | Default       | Description                |
| -------------------------- | ------------- | ------------- | -------------------------- |
| Htlb_HasData               | bool          | false         | if have data               |
| Htlb_MainStory             | long          | 0             |                            |
| Htlb_MainStoryFormat       | string        | string.Empty  |                            |
| Htlb_MainExtra             | long          | 0             |                            |
| Htlb_MainExtraFormat       | string        | string.Empty  |                            |
| Htlb_Completionist         | long          | 0             |                            |
| Htlb_CompletionistFormat   | string        | string.Empty  |                            |
| Htlb_Solo                  | long          | 0             |                            |
| Htlb_SoloFormat            | string        | string.Empty  |                            |
| Htlb_CoOp                  | long          | 0             |                            |
| Htlb_CoOpFormat            | string        | string.Empty  |                            |
| Htlb_Vs                    | long          | 0             |                            |
| Htlb_VsFormat              | string        | string.Empty  |                            |


# Code integration example with options "Custom theme integration"

## Show a element if there is data
```
<StackPanel Tag="{DynamicResource Htlb_HasData}">
    <StackPanel.Style>
        <Style TargetType="{x:Type Label}" BasedOn="{StaticResource BaseStyle}">
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>
</StackPanel>
```

## Show a element if the plugin is actived
```
<StackPanel Tag="{DynamicResource Htlb_HasData}">
    <StackPanel.Style>
        <Style TargetType="{x:Type Label}" BasedOn="{StaticResource BaseStyle}">
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>
</StackPanel>
```

## Show a element if there is data and the plugin is actived
```
<StackPanel Tag="{DynamicResource Htlb_HasData}">
    <StackPanel.Style>
        <Style TargetType="{x:Type Label}" BasedOn="{StaticResource BaseStyle}">
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>
</StackPanel>
```

## Show a progress bar with title
```
<StackPanel Name="PART_hltbProgressBarWithTitle" With="optional" Height="optional" />
```
![](https://i.imgur.com/zwws5fd.jpg)

## Show a progress bar
```
<StackPanel Name="PART_hltbProgressBar" With="optional" Height="optional" />
```
![](https://i.imgur.com/Dg3ppSm.jpg)

## Create a custom button what open plugin view
```
<Button Name="PART_HltbCustomButton">your custom template here</Button>
```