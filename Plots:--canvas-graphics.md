**Introduction**

HTML canvas element graphics can be used to display any type of bit-mapped graphics, or vector-graphics mapped to a bit-map. Canvas graphics could be used to display x,y data plots, however, we use the flot.js library in our projects to display x,y plots. See the wiki page on x,y plots. 

Currently, we are using canvas graphics for space-time plots. This type of plot is used to show a variable value that changes as a function of time and one space dimension. The variable value is encoded as an RGB color and a colored rectangle placed at an x,y coordinate position corresponding to its location in simulation time and space. 

A variable that changes in two space dimensions but not in time can also be represented in the same type of plot, with the second space dimension replacing time.

The graphic or plot can be static or can change dynamically with real, display time. For space-time plots changing dynamically, older space data are dropped at each display time step and newer space data are added at the other side of the plot.

**Pixels and canvas elements**

Canvas elements need special attention when specifying their width and height in pixels. Their width and height should only be specified as attributes in the HTML canvas element tag with no units (e.g., width="500"), and not in CSS. Width and height values set in CSS for canvas elements appear to be ignored. If not specified in the canvas tag, the defaults of 300 wide and 150 high are assigned.

Colored rectangles are placed on the canvas using the context.fillRect statement, e.g., context.fillRect(x,y,xSize,ySize). In this example, x and y specify the horizontal and vertical positions, respectively, of the top-left corner of the rectangle from the top-left corner of the canvas. Increasing y values are further down the canvas. In this example, xSize and ySize specify the horizontal and vertical size of the colored rectangle in pixels. 

For complete coverage of the canvas with rectangles over a space-time plot with time on the horizontal axis, for example, xSize should equal to the canvas width divided by the number of times (vertical columns) to be plotted. Then ySize would be equal to the canvas height divided by the number of space divisions (horizontal rows). 

**Current data array structure** 

Data values are stored in a 3D array. For our current space-time plots, the first index specifies the variable. The second index specifies the horizontal position in terms of number of pixels horizontally across the canvas. The third index specifies the vertical position in terms of the number of pixels vertically down the canvas. The value contained in the array location specified by three index values is the value of the specified variable at the specified location. In our current space-time plots, during plotting, a corresponding RGB value is computed and then a rectangle is placed on the canvas at the specified location. 

**Plot information** 

The object plotsObj, which is defined in the file process_plot_info.js, contains information about plots to be placed on a web page. The object plotsObj contains one or more top-level child objects, each of which contains other objects, some of whom themselves contain child objects. Each plot to be placed on a page is specified by one of the top-level children of the parent plotsObj object. The information contained by a top-level child object includes the minimum and maximum values of each of the plot axes (x,y,z), axis labels, legend positions, etc. 

When used for a space-time canvas plot, information from the plotsObj for the plot would be used to convert x and y values into canvas pixel coordinate locations for assigning to the 3D data array and for plotting. 

**Alternative data array structures**

The index assignments described above are those currently in use. A different assignment could be made, e.g., the last array index could specify the variable. We haven't determined whether or not there is a speed advantage with Javascript for alternative index assignments. 

Another 3D array structure could also be used. This structure would be similar to that used here for x,y plots. See the wiki page on x,y plots. In that 3D array structure, the first index specifies the variable. The second index specifies the number of a "data point" (x,y,z value set) in a sequence of data points. The third index specifies the axis. A value of 0 for the third index specifies the horizontal (x) axis, a value of 1 specifies the vertical (y) axis, and a value of 2 specifies the z axis value that is to be color encoded. The value stored at the array location specified by the three index values is the x variable value (third index = 0), the y variable value (third index = 1), or the z variable value (third index = 2). When used for a space-time canvas plot, information from the plotsObj for the plot, as contained in the process_plot_info.js file, would be used to convert x and y values into canvas pixel coordinate locations for plotting. 

A 2D array structure could also be used. The first index specifies the variable. The second index specifies the number of a "data point" (a value corresponding to an x,y,z value set) in a sequence of data points. The sequence of data points would be, for example, all the plot rectangles across the top row of the plot, followed by all the rectangles across the second row of the plot, etc. The total number of data points would be the product of the number of plot rectangles in a row across the canvas times the number of plot rectangles in a column down the canvas. The value contained in the array location specified by two index values is the value of the specified variable (z axis value to be color encoded) at the specified location. The plotting function would need to take into account to the sequence of plot rectangles used and the number of horizontal and vertical plot rectangles. 

Removing the index that specifies the variable would reduce the dimension of the array by one. The 2D array structure would be reduced to a 1D array unique to a specific variable. 

