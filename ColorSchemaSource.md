## Property name:
ColorSchemaSource

## Description:
With this property you can specify where the file for the color schemes plug-in is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [ColorSchemaCDN](ColorSchemaCDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [ColorSchemaPathFilename](ColorSchemaPathFilename) is inserted to the html file.

## Default value:
CDN

## Sample code:
```vba
myChart.ColorSchemaSource= chScriptSource.CDN
```
## Related to:
[ColorSchemaCDN](ColorSchemaCDN), [ColorSchemaPathFilename](ColorSchemaPathFilename)