## Class name
Plugin_ColorSchemes

## Purpose / Description
This class contains the properties related to the chart.js plugin colorschemes script.

## Methods
* [SavePluginToDisk](#saveplugintodisk)

## Properties
* [CDN](#cdn)
* [PathFileName](#pathfilename)
* [Source](#source)
<br>

## Detailed description
The following sections contain a detailed description of the properties and methods.
<br>
<br>

## SavePluginToDisk

### Description:
Calling this method saves the colorschemes plugin in the path of the database.

### Sample code:
```vba
BAC.Scripts.Plugin_ColorSchemes.SavePluginToDisk
```

### Related to:
--

## CDN

### Description:
With this property you pass the url of the cdn of the colorschemes plugin.

### Default value:
https://cdn.jsdelivr.net/npm/chartjs-plugin-colorschemes

### Sample code:
```vba
BAC.Scripts.Plugin_ColorSchemes.CDN = "https://cdn.jsdelivr.net/npm/chartjs-plugin-colorschemes"
```
### Related to:
[Source](#Source), [PathFilename](#PathFilename)

## PathFilename

### Description:
With this property you pass the path to the colorschemes plugin.

### Default value:
CurrentProject.Path & "\chartjs-plugin-colorschemes.min.js""

### Sample code:
```vba
BAC.Scripts.Plugin_ColorSchemes.PathFilename = CurrentProject.Path & "\chartjs-plugin-colorschemes.min.js"
```
### Related to:
[Source](#Source), [CDN](#CDN)

## Source

### Description:
With this property you can specify where the colorschemes plugin file is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [CDN](#CDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [PathFilename](#PathFilename) is inserted to the html file.

### Default value:
CDN

### Sample code:
```vba
BAC.Scripts.Plugin_ColorSchemes.Source = chScriptSource.CDN
```
### Related to:
[CDN](#CDN), [PathFilename](#PathFilename)