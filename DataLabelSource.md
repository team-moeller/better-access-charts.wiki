## Property name:
DataLabelSource

## Description:
With this property you can specify where the file for the data label plug-in is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [DataLabelCDN](DataLabelCDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [DataLabelPathFilename](DataLabelPathFilename) is inserted to the html file.

## Default value:
CDN

## Sample code:
```vba
myChart.DataLabelSource= chScriptSource.CDN
```
## Related to:
[DataLabelCDN](DataLabelCDN), [DataLabelPathFilename](DataLabelPathFilename)