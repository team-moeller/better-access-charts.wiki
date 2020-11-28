## Property name:
DataSourceRecordset

## Description:
With this property you pass an open recordset that contains the data to be displayed in the chart.

## Default value:
--

## Sample code:
```vba
Set rst = CurrentDb.OpenRecordset("Select * from tbl_DemoData order by pkid desc")
Set myChart.DataSourceRecordset = rst
```
## Related to:
[DataSourceDataFieldName](DataSourceDataFieldName), [DataSourceLabelFieldName](DataSourceLabelFieldName), [DataSourceObjectName](DataSourceObjectName), [DataSourceSQLStatement](DataSourceSQLStatement)
