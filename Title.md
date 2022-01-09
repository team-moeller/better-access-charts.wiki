## Class name
Title

## Purpose / Description
This class contains methods and properties corresponding to the title.

## Methods
* none

## Properties
* [Position](#position)
* [Show](#show)
* [Text](#text)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## Position

### Description:
With this property you specify the position of the title.

### Possible values:
* posTop
* posLeft
* posBottom
* posRight

### Default value:
posTop

### Sample code:
```vba
myChart.TitlePosition = posTop
```

### Related to:
[Show](show), [Text](text)

## Orderxxxxxxxxxxxxxxxxxxxxx

### Description:
With this property you can control the sort order of the columns.

### Possible values:
- key_a_to_z
- value_a_to_z
- value_z_to_a

### Default value:
key_a_to_z

### Sample code:
```vba
myPivot.Columns.Order = key_a_to_z
```

### Related to:
[Rows.Order](rows#order)

## ShowTotals

### Description:
With this property you can control whether the totals for the columns are shown in the pivot table or not.

### Default value:
True

### Sample code:
```vba
myPivot.Columns.ShowTotals = True
```

### Related to:
[Rows.ShowTotals](rows#showtotals)