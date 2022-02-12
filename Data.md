## Class name
Data

## Purpose / Description
This class holds the data in a format optimized for chart.js.

## Methods
* [AddData](#adddata)
* [AddDatasetName](#adddatasetname)
* [AddLabel](#addlabel)
* [AddLabels](#addlabels)

## Properties
* none
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## AddData

### Description:
This method adds a series of values to the named dataset

### Parameters
* TheDataset :: Name of the dataset, if no dataset with this name is available, one will be created
* TheData :: string with data values in the format of the defined chart type

### Default value:
--

### Sample code:
```vba
myChart.Chart.Data.AddData "MyDemoData", "1,2,3,4,5,6"
```
### Related to:
--

## AddDatasetName

### Description:
This method initializes and names a new dataset.

### Parameters
* TheDatasetName

### Default value:
--

### Sample code:
```vba
myChart.Data.AddDatasetName "DemoData"
```
### Related to:
--

## AddLabel

### Description:
This method adds a single label.

### Parameters
* TheLabel

### Default value:
--

### Sample code:
```vba
myChart.Chart.Data.AddLabel "Demo"
```
### Related to:
--

## AddLabels

### Description:
This method adds a list of labels.

### Parameters
* TheLabels :: array or comma separated list

### Default value:
--

### Sample code:
```vba
myChart.Chart.Data.AddLabels "Jan,Feb"
```
### Related to:
--