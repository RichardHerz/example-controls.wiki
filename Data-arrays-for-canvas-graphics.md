**Introduction**

HTML canvas element graphics can be used to display any type of bit-mapped graphics, or vector-graphics mapped to a bit-map. 

Currently, we are using canvas graphics for space-time plots. This type of plot is used to show a variable value that changes as a function of time and one space dimension. The variable value is encoded as an RGB color and placed at an x,y coordinate position corresponding to its location in simulation time and space. 

A variable that changes in two space dimensions but not in time can also be represented in the same type of plot, with the second space dimension replacing time.

The graphic or plot can be static or can change dynamically with real, display time. For space-time plots changing dynamically, older space data are dropped at each display time step and newer space data are added at the other side of the plot.

Canvas graphics could be used to display x,y data plots, however, we use the flot.js library in our projects to display x,y plots. See the wiki page on x,y plots. 

**Pixels and canvas elements**



**Current data array structure** 

Data values are stored in a 3D array. For our current space-time plots, the first index specifies the variable whose values are to be shown in the plot. On a space-time plot, only one variable value can be shown, so multiple variables, as specified by different value of the first index, would be used in multiple space-time plots on the same web page. The second index specifies the horizontal position in terms of number of pixels horizontally across the canvas. The third index specifies the vertical position in terms of the number of pixels vertically across the canvas. The value contained in the array location specified by three index values is the value of the specified variable at the specified location. In our current space-time plots, the variable value is normalized to 0-1 and then a corresponding RGB value is computed and then a rectangle is placed on the canvas at the specified location. 





