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
<Label Content="visible when has data" Tag="{DynamicResource Htlb_HasData}" 
       Visibility="{Binding RelativeSource={RelativeSource Self}, Path=Tag, Converter={StaticResource BooleanToVisibilityConverter}}" />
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