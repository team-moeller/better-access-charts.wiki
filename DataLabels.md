## Class name
DataLabels

## Purpose / Description
This class contains methods and properties corresponding to the datalabels.

## Sub-Classes
* [Font](font)

## Methods
* none

## Properties
* [Anchor](#anchor)
* [Show](#show)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## Anchor

### Description:
With this property you can specify where the chart.js file is located.

### Possible values:
* anStart
* anCenter
* anEnd

The values are described in the official documentation: [Anchoring](https://chartjs-plugin-datalabels.netlify.app/guide/positioning.html#anchoring)

### Default value:
--

### Sample code:
```vba
myChart.Chart.DataLabels.Anchor= chDataLabelAnchor.anEnd
```
### Related to:
[Show](#show)

## Show

### Description:
If set to TRUE data labels for each data series are shown.

### Default value:
False

### Sample code:
```vba
myChart.Chart.DataLabels.Show = True
```

### Related to:
[Anchor](#anchor)
