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
myChart.Title.Position
```

### Related to:
[Show](#show), [Text](#text)

## Show

### Description:
With this property you can specify if a title is shown.

### Default value:
False

### Sample code:
```vba
myChart.Title.Show = True
```

### Related to:
[Position](#position), [Text](#text)

## xxxxxxxxxxxxxxxxxxxxxxxxShowTotals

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