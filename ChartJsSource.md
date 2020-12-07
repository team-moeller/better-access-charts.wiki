## Property name:
ChartJsSource

## Description:
With this property you can specify where the chart.js file is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [ChartJsCDN](ChartJsCDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [ChartJsPathFilename](ChartJsPathFilename) is inserted to the html file.

## Default value:
CDN

## Sample code:
```vba
myChart.ChartJsSource= chChartJsSource.CDN
```
## Related to:
[ChartJsCDN](ChartJsCDN), [ChartJsPathFilename](ChartJsPathFilename)