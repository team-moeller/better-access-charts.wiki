## Property name:
DataLabelAnchor

## Description:
With this property you can specify where the chart.js file is located.

Possible values are:
* anStart
* anCenter
* anEnd

When you choose "CDN" then the url in the property [ChartJsCDN](ChartJsCDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [ChartJsPathFilename](ChartJsPathFilename) is inserted to the html file.

## Default value:
--

## Sample code:
```vba
myChart.DataLabelAnchor= chDataLabelAnchor.anEnd
```
## Related to:
[ShowDataLabel](ShowDataLabel)