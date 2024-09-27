
## Class name
Legend_Title

## Purpose / Description
This class contains methods and properties related to the title of the legend.

## Sub-Classes
* [Font](font)

## Methods
* none

## Properties
* [Align](#align)
* [Show](#show)
* [Text](#text)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>
## Align

### Description:
With this property you specify the alignment of the legend title.

### Possible values:
* alStart
* alCenter
* alEnd

### Default value:
chAlign.alCenter

### Sample code:
```vba
myChart.Legend.Title.Align = chAlign.alEnd
```

### Related to:
[Show](#show), [Text](#text)
## Show

### Description:
With this property you can specify if a title for the legend is shown.

### Default value:
False

### Sample code:
```vba
myChart.Legend.Title.Show = True
```

### Related to:
[Align](#align), [Text](#text)

## Text

### Description:
In this property you pass the text that will be displayed as the title of the legend.

### Default value:
- (nothing)

### Sample code:
```vba
myChart.Legend.Title.Text = "I am the title"
```

### Related to:
[Show](#show), [Align](#align)