## Class name
RadialAxis / XAxis / YAxis

## Purpose / Description
This class contains methods and properties corresponding to the Radial-, the X- and the Y-Axis.

## Sub-Classes
* [Grid](grid)

## Sub-Classes
* [Grid](grid)

## Methods
* none

## Properties
* [AxisType](#axistype)
* [BeginAtZero](#beginatzero)
* [LabelText](#labeltext)
* [Show](#show)
* [StepSize](#stepsize)
* [TicksMax](#ticksmax)
* [TicksMin](#ticksmin)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## AxisType

### Description:
In this property you can control the type of the axis.<br>
Usually, the default value gives satisfactory results.<br>
This property is not available for radial axis.

### Possible values:
- (not defined)
- linear
- logarithmic
- category
- time
- timeseries

### Default value:
- (not defined)
This will lead to "linear" for dates and numbers and "category" for textual values.

### Sample code:
```vba
myChart.Chart.XAxis.AxisType = chAxisType.atLogarithmic
```

### Related to:
--

## BeginAtZero

### Description:
With this property you can specify if the axis starts with zero instead of the smallest value.

### Default value:
False

### Sample code:
```vba
myChart.Chart.XAxis.BeginAtZero= True
```

### Related to:
[TicksMin](#ticksmin), [TicksMax](#ticksmax)

## LabelText

### Description:
In this property you pass the text for the label of the axis.<br>
This property is not used by radial axis.

### Default value:
--

### Sample code:
```vba
myChart.Chart.XAxis.LabelText = "Demo for x-axes label"
```

### Related to:
[Show](#show)

## Show

### Description:
With this property you can specify if an axis is shown.

### Default value:
The default value depends on the chart type:
* Line, Bar, Bubble, Scatter: True
* Radar, Doughnut, Pie, PolarArea: False

### Sample code:
```vba
myChart.Chart.XAxis.Show = True
```

### Related to:
[LabelText](#labeltext)

## StepSize

### Description:
This property allows you to control the increment of the ticks on the axis.

### Default value:
--

### Sample code:
```vba
myChart.Chart.XAxis.StepSize = 2
```

### Related to:
[TicksMax](#ticksmax), [TicksMin](#ticksmin)

## TicksMax

### Description:
In this property you pass the maximum value for the ticks of the axis. This can be a number, a date or the name of a category.<br>
In polar and radar charts only, numbers are allowed.

### Default value:
--

### Sample code:
```vba
myChart.Chart.XAxis.TicksMax = 2
```

### Related to:
[StepSize](#stepsize), [TicksMin](#ticksmin), [BeginAtZero](#beginatzero)

## TicksMin

### Description:
In this property you pass the minimum value for the ticks of the axis. This can be a number, a date or the name of a category.<br>
In polar and radar charts only, numbers are allowed.

### Default value:
--

### Sample code:
```vba
myChart.Chart.XAxis.TicksMin = 2
```

### Related to:
[StepSize](#stepsize), [TicksMax](#ticksmax), [BeginAtZero](#beginatzero)