## Class name
Chart

## Purpose / Description
This class contains methods and properties corresponding to the chart.

## Sub-Classes
* [ColorSchema](colorschema)
* [Data](data)
* [DataLabels](datalabels)
* [DataSource](datasource)
* [Defaults](defaults)
* [Legend](legend)
* [RadialAxis](axis)
* [Title](title)
* [XAxis](axis)
* [YAxis](axis)

## Methods
* [CreateChart](#createchart)
* [Init](#init)

## Properties
* [AreaFilled](#areafilled)
* [AspectRatio](#aspectratio)
* [BackgroundColor](#backgroundcolor)
* [ChartType](#charttype)
* [Control](#control)
* [DisplayIn](#displayin)
* [Horizontal](#horizontal)
* [ImageControl](#imagecontrol)
* [SaveHtmlFileForDebugging](#savehtmlfilefordebugging)
* [ShowDownloadLink](#showdownloadlink)
* [StackedChart](#stackedchart)
* [WebBrowserActiveX](#webbrowseractivex)
* [WebBrowserControl](#webbrowsercontrol)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## AreaFilled

### Description:
With this property you can specify, if the area under a line chart or in a radar chart is filled.

### Default value:
False

### Sample code:
```vba
myChart.AreaFilled = True
```

### Related to:
[ChartType](#charttype), [Horizontal](#horizontal), [StackedChart](#stackedchart)


## AspectRatio

### Description:
With this property you can control the aspect ratio of the chart.

### Default value:
2

### Sample code:
```vba
myChart.AspectRatio = 2
```

### Related to:
--


## BackgroundColor

### Description:
With this property you can specify the background color of the chart. By default, the background is transparent.

You can specify the background color in four ways:
* rgba-code: rgba(77,22,66,0.5)
* rgb-code: rgb(128,255,73)
* hex-code: #FF77A1
* color name: green

### Default value:
{empty}, which leads to transparent

### Sample code:
```vba
myChart.BackgroundColor = "rgb(255,123,147)"
```

### Related to:
--


## ChartType

### Description:
Here you can specify the chart type.
The following values are available:
* Line
* Bar
* Radar
* Doughnut
* Pie
* PolarArea
* Bubble
* Scatter

### Default value:
BarChart

### Sample code:
```vba
myChart.ChartType = chChartType.Line
```

### Related to:
[AreaFilled](#areafilled), [Horizontal](#horizontal), [StackedChart](#stackedchart)


## Control

### Description:
This property is write only.<br>
This property accepts an object and assigns that control to the appropriate property according to its type.

### Default value:
--

### Sample code:
```vba
Set myChart.Control = Me.ctlWebbrowser
```

### Related to:
--


## CreateChart

### Description:
Calling this method creates the chart and displays it in the control specified via "DisplayIn" property.

### Sample code:
```vba
myChart.CreateChart
```

### Related to:
[DisplayIn](#displayin)


## DisplayIn

### Description:
Here you can specify where the created chart is shown.
The following values are available:
* chWebBrowserControl
* chWebBrowserActiveX
* chImageControl
* chSystemBrowser

### Default value:
chWebbrowserControl

### Sample code:
```vba
myChart.DisplayIn = chDisplayIn.chWebbrowserControl
```

### Related to:
[CreateChart](#createchart)


## Horizontal

### Description:
Here you can specify where the created chart is shown.
The following values are available:
* chWebBrowserControl
* chWebBrowserActiveX
* chImageControl
* chSystemBrowser

### Default value:
False

### Sample code:
```vba
myChart.Horizontal = True
```

### Related to:
[ChartType](#charttype), [AreaFilled](#areafilled), [StackedChart](#stackedchart)


## Init

### Description:
Calling this method, you can initialize the chart with some optional parameters. 

### Parameters
* [TheControl](#control)  :: Reference to the control where the chart should be shown
* [ChartType](#charttype)  :: Type of chart to draw
* DataSourceType  :: Type of datasource
* DataSource  :: Data source
* [DataFieldNames](https://github.com/team-moeller/better-access-charts/wiki/datasource#datafieldnames)  :: List of fieldnames for the data
* [LabelFieldName](https://github.com/team-moeller/better-access-charts/wiki/datasource#labelfieldname)  :: Name of the label field

### Sample code:
```vba
myChart.Init(Me.ctlWebBrowser)
```

### Related to:
--


## ImageControl

### Description:
In this property you pass a reference to the image control in which the chart is to be displayed.<br>
By setting this property the value for the property [DisplayIn](#displayin) is set to "chImageControl".

### Default value:
--

### Sample code:
```vba
Set myChart.WebBrowserActiveX = Me.imgChart
```

### Related to:
[DisplayIn](#displayin)


## SaveHtmlFileForDebugging

### Description:
When set to true the html string is saved in a file for debugging.<br>
Path: Current Project<br>
Filename: BetterAccessChart_{WebBrowserControlName}.html

### Default value:
False

### Sample code:
```vba
myPivot.SaveHtmlFileForDebugging = True
```

### Related to:
--


## ShowDownloadLink

### Description:
With this property you can specify, if a link is shown to download the actual state of the chart as a picture.

### Default value:
False

### Sample code:
```vba
myChart.ShowDownloadLink = True
```

### Related to:
--


## StackedChart

### Description:
With this property you control whether the datasets are displayed as stacked.

Only available in the following chart types:
* Line
* Bar
* HorizontalBar

### Default value:
False

### Sample code:
```vba
myChart.StackedChart = True
```
### Related to:
[ChartType](#charttype), [AreaFilled](#areafilled), [Horizontal](#horizontal)


## WebBrowserActiveX

### Description:
In this property you pass a reference to the web browser activex control in which the chart is to be displayed.<br>
By setting this property the value for the property [DisplayIn](#displayin) is set to "chWebBrowserActiveX".

### Default value:
--

### Sample code:
```vba
Set myChart.WebBrowserActiveX= Me.ctlWebbrowserActiveX
```

### Related to:
[DisplayIn](#displayin)


## WebBrowserControl

### Description:
In this property you pass a reference to the web browser control in which the chart is to be displayed.<br>
By setting this property the value for the property [DisplayIn](#displayin) is set to "chWebBrowserControl".

### Default value:
--

### Sample code:
```vba
Set myChart.WebBrowserControl= Me.ctlWebbrowser
```

### Related to:
[DisplayIn](#displayin)