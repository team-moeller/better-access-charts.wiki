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
--

### Sample code:
```vba
myChart.Animation.Duration = 1000
```
### Related to:
--


## Easing

### Description:
With this property you can set the easing of the animation.

Easing functions specify the rate of change of a parameter over time.

This website shows how the concept works: [https://easings.net/](https://easings.net/)

### Possible values:
See [https://easings.net/](https://easings.net/)

### Default value:
{empty}, which leads to 'easeOutQuart'

### Sample code:
```vba
myChart.Animation.Easing = chAnimation.easeOutQuart
```
### Related to:
--