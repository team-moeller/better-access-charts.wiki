## Class name
Legend

## Purpose / Description
This class contains methods and properties related to the legend.

## Sub-Classes
* [Font](font)
* [Title](legend_title)

## Methods
* none

## Properties
* [Align](#align)
* [Position](#position)
* [Show](#show)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## Align

### Description:
With this property you specify the alignment of the legend.

### Possible values:
* alStart
* alCenter
* alEnd

### Default value:
chAlign.alCenter

### Sample code:
```vba
myChart.Legend.Align = chAlign.alEnd
```

### Related to:
[Show](#show)

## Position

### Description:
With this property you specify the position of the legend.

### Possible values:
* posTop
* posLeft
* posBottom
* posRight

### Default value:
chPosition.posTop

### Sample code:
```vba
myChart.Legend.Position = chPosition.posTop
```

### Related to:
[Show](#show)

## Show

### Description:
With this property you can specify if a legend is shown.

### Default value:
False

### Sample code:
```vba
myChart.Legend.Show = True
```

### Related to:
[Position](#position)