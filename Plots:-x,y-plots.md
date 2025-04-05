**Introduction** 

We also refer to x,y plots as profile plots (static) and strip charts (scrolling). 

The [flot library](http://www.flotcharts.org/) is used for this type of plots. Flot is a Javascript plotting library for use with the [jQuery library](https://jquery.com/). We also use the [flot axislabels](https://github.com/markrcote/flot-axislabels) project to place labels on the axes. 

There are many other plotting libraries for data visualization available for use with javascript.

Plots can be static or can change dynamically with real, display time. For plots changing dynamically, older data are dropped at each display time step and newer data are added at the other side of the plot. 

**Data array structure** 

Data values are stored in a 3D array. The first index specifies the variable. The second index specifies the number of a "data point" (x,y value pair) in a sequence of data points. The third index specifies the axis. A value of 0 for the third index specifies the horizontal (x) axis, whereas a value of 1 specifies the vertical (y) axis. The value stored at the array location specified by the three index values is the x variable value (third index = 0) or the y variable value (third index = 1). One or more variables, as specified by the first index, can be plotted on the same plot. 

**Plot information** 

The object plotsObj, which is defined in the file process_plot_info.js, contains information about plots to be placed on a web page. The object plotsObj contains one or more top-level child objects, each of which contains other objects, some of whom themselves contain child objects. Each plot to be placed on a page is specified by one of the top-level children of the parent plotsObj object. The information contained by a top-level child object includes the minimum and maximum values of each of the plot axes (x,y1,y2), axis labels, legend positions, etc. 

