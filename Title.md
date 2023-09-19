## Class name
Title / SubTitle

## Purpose / Description
This class contains methods and properties corresponding to the title and the subtitle.

## Sub-Classes
* [Font](font)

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
With this property you specify the position of the (sub)title.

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
With this property you can specify if a (sub)title is shown.

### Default value:
False

### Sample code:
```vba
myChart.Title.Show = True
```

### Related to:
[Position](#position), [Text](#text)

## Text

### Description:
In this property you pass the text that is to be displayed as (sub)title.

### Default value:
"My first Better Access Chart"

### Sample code:
```vba
myChart.Title.Text = "I love Better Access Charts"
```

### Related to:
[Show](#show), [Position](#position)