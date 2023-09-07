## Class name
RadialAxis / XAxis / YAxis

## Purpose / Description
This class contains methods and properties corresponding to the Radial-, the X- and the YAxis.

## Methods
* none

## Properties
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
[BeginAtZero](#beginatzero), [Show](#show), [TicksMin](#ticksmin), [TicksMax](#ticksmax)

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
In this property you can control the step size of the ticks on the x-axis.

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
[Show](#show), [TicksMin](#ticksmin), [BeginAtZero](#beginatzero)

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
[Show](#show), [TicksMax](#ticksmax), [BeginAtZero](#beginatzero)