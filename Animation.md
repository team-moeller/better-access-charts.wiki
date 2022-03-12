## Class name
Animation

## Purpose / Description
This class contains methods and properties corresponding to the animation.

## Methods
* none

## Properties
* [Duration](#duration)
* [Easing](#easing)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## Duration

### Description:
With this property you can set the duration of the animation.

The value is given in milliseconds. So, for the duration of one second you enter the value 1000.

### Default value:
none

### Sample code:
```vba
myChart.Animation.Duration = 1000
```
### Related to:
--


## Easing

### Description:
With this property you pass the name of the color schema.

A full list of available color schemes can be found here:
[https://nagix.github.io/chartjs-plugin-colorschemes/colorchart.html](https://nagix.github.io/chartjs-plugin-colorschemes/colorchart.html)

### Default value:
brewer.Paired12

### Sample code:
```vba
myChart.Chart.ColorSchema.Name = "brewer.Paired12"
```
### Related to:
--