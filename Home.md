
# Set Cover Problem:
In **Set Cover problem** we have some points and some polygons on the plane, which each point placed inside at least one polygon and each polygon can contain zero or more points. each polygon with it's inside points is considered as a set.
goal of this  problem is to select minimum number of sets to cover all points in the plane.
In this program, approximation algorithm to solving this problem, has been implemented that in it, you can draw sets manually and run algorithm step by step and see the results.

**Drawing points and lines:**
you can locate points on the plane and then clustering them.
To add point you must select point mode from right panel of program and then click on the plane.
Then for clustering points, you must change mode to line from the right panel of the program and then click on the plane for drawing line. by drawing lines you can create a polygon by connecting last line to first line. to connect last line to first line you can click on first line or double click on the plane.
The sequence of operations is not important. that is, you can draw polygons first and then add points inside of polygons to generate sets or vice versa.
Name of created sets with it's number of points is showing in left panel of program.

**Sets Modifying:**
If you want change the location of points or polygons or lines you can undo your action and change it by Ctrl+Z.

**Running the algorithm:**
After specifying sets, you can run algorithm step by step, by clicking on Next step button.
To run program automatically, Just click on Run button.
After finish steps or complete the run, the selected sets will be shown as sorted in a dialog box.

**Generate random sets:**
If you want to generate random sets, you can click on the Random button, and it will be generate random sets.

**Clear content:**
To clear all content of the plane, you can click on the Reset button.

