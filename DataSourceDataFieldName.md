## Property name:
DataSourceDataFieldName

## Description:
In this property you pass the name(s) of the field(s) that contains the data to be displayed.

* If you pass one fieldname one dataset is generated.
* If you pass an array of fieldnames multiple datasets are generated.

## Default value:
--

## Sample code:
```vba
myChart.DataSourceDataFieldName = "Dataset1"
'or
myChart.DataSourceDataFieldName = Array("Dataset1", "Dataset2", "Dataset3")
```

## Related to:
[DataSourceLabelFieldName](DataSourceLabelFieldName), [DataSourceObjectName](DataSourceObjectName), [DataSourceRecordset](DataSourceRecordset), [DataSourceSQLStatement](DataSourceSQLStatement)