## Class name
ChartJS

## Purpose / Description
This class contains the properties related to the chart.js script.

## Methods
* [SaveToDisk](#savetodisk)

## Properties
* [CDN](#cdn)
* [PathFileName](#pathfilename)
* [Source](#source)
<br>

## Detailed description
The following sections contain a detailed description of the properties and methods.
<br>
<br>

## SaveToDisk

### Description:
Calling this method saves the chart.js file in the path of the database.

### Sample code:
```vba
BAC.Scripts.ChartJS.SaveToDisk
```

### Related to:
--

## CDN

### Description:
With this property you pass the url of the cdn of chart.js.

### Default value:
https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.0.1/chart.umd.min.js

### Sample code:
```vba
BAC.Scripts.ChartJS.CDN = "https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.0.1/chart.umd.min.js"
```
### Related to:
[Source](#Source), [PathFilename](#PathFilename)

## PathFilename

### Description:
With this property you pass the path to the chart.js file.

### Default value:
CurrentProject.Path & "\Chart.umd.min.js"

### Sample code:
```vba
BAC.Scripts.ChartJS.PathFilename = CurrentProject.Path & "\chart.umd.min.js"
```
### Related to:
[Source](#Source), [CDN](#CDN)

## Source

### Description:
With this property you can specify where the chart.js file is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [CDN](#CDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [PathFilename](#PathFilename) is inserted to the html file.

### Default value:
CDN

### Sample code:
```vba
BAC.Scripts.ChartJS.Source = chScriptSource.CDN
```
### Related to:
[CDN](#CDN), [PathFilename](#PathFilename)