# Objectives of this document
This document is intended to provide an overview of the further development. It's not about listing every single little feature. It's much more about conveying the big picture of the next steps.

### ✔Level 0: Complete the proof of concept
The first step is to prove that the principle works. In addition, dependencies should be identified and, if possible, eliminated.

This eliminates the main risks, and nothing stands in the way of further development.

### ✔Level 1: Simple data binding
This step is about enabling simple data binding. The project only makes sense if it is possible to generate a chart directly from the data of a table, a query, or a recordset. It should also be possible to select the chart type.

These two steps provide the essential functions for creating charts.
### ✔Level 2: Simple enhancements
This step is about adding simple enhancements to the chart. First it should be possible to add a title and a legend and specify its positions. Some basic specifications of the axes would be helpful too.

### ✔Level 3: Multiple datasets
With multiple datasets it is possible to make comparisons between the data series. This is also the basis for stacked charts.

### ✔Level 4: Influence the appearance
This step is about customizing colors and fonts. The two missing chart types bubble and scatter should be made available.

### ✔Level 5: Refactor the class module
This step is about dividing the class module with its 47 properties into different classes. This increases clarity and improves programmability.

### ✔Level 6: Support use in reports
This step is about finding a solution how to use Better Access Charts in reports.

### ✔Level 7: Adaption to the new Access webbrowser control
This step is about the necessary changes to adapt the new Access webbrowser control.

### ✔Level 8: Adaptation to chart.js V3
This step is about making the necessary adjustments for version 3 of chart.js.

## ✔Level 9: Adaptation to chart.js V4
This step is about making the necessary adjustments for version 4 of chart.js.

# Level next
In further expansion stages, the aim will be to gradually implement further options in order to improve the functionality and to influence the appearance of the chart.
* second axis (x, y)
* revise the integration of chart.js
