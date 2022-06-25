### Using guide
In order to use the library, the following tags: <script src="https://cdn.jsdelivr.net/npm/nerdamer@latest/nerdamer.core.js"></script>, <script src="https://cdn.jsdelivr.net/npm/nerdamer@latest/Algebra.js"></script>, <script src="https://cdn.jsdelivr.net/npm/nerdamer@latest/Calculus.js"></script> and <script src="https://cdn.jsdelivr.net/npm/nerdamer@latest/Solve.js"></script> schould be included in the head tag before the tag that imports this library.
### Classes
1. ODESystem2d - A class for two dimensional autonomous differential equations. The class is based on the nerdamer symbolic mathematics library, so the expressions should be in the nerdamer format (e.g. "x^2 + x*y - 1"). Note that multiplication should always be denoted by `*` sign, "xy" would not count as "x*y".
    - Constructor:
        * dot_x - the expression for the time derivative of x
        * dot_y - the expression for the time derivative of y
        * root_threshold - the threshold for equilibrium point search: if both the time derivative of x and the time derivative of y at the point (x0, y0) have the distance to zero less than root_threshold, then the point (x0, y0) is considered an equilibrium point
        * newton_max_steps - the maximal number of iterations in the Newton's method when searching for equilibrium points
    - Methods:
        * linearized(`at_x`, `at_y`) - makes the linearized differential equation system from the system `this` object describes. The linearized differential equation system is returned as a new ODESystem2d object
        * focus_type(`at_x`, `at_y`) - the type of the equilibrium point at the given equilibrium point's coordinates
        * right_part(`x` `y`) - an array containing the expression for the time derivative of x (`x`, `y`) as its first entry and the expression for the time derivative of y at (`x`, `y`) as its second entry. The function is built from the nerdamer fromat into an ordinary JS function, so it schould not be used as a symbolic mathematics expression
        * equilibrium_points(`x_arr`, `y_arr`) - an array of equilibrium points found by searching using an iterative method with starting values from grid formed by arrays `x_arr` and `y_arr`
        * latex() - returns an array of two elements with LaTeX notations for the expression for the time derivative of x and the expression for the time derivative of y
2. Streamplot - A class for drawing the streamplot (similar to streamplot from matplotlib). An object of this class schold be bound to a canvas element and optionally, to a div element (to write the equilibrium points' types there). Along with drawing streams, it is also capable of drawing one long phase space trajectory. In order to draw it, the switchMode method schold be called and then the user schold click on the point where the long phase space trajectory schould start. Another way to do so is to call a dedicated method called addLongTrajectory. The long phase space trajectory is drawn using [odex](https://github.com/littleredcomputer/odex-js) library, while streams are plotted using the Euler's method. Moreover, the class is capable of automatically finding equilibrium points and determining their types.
    - Constructor:
        * f - an object of ODESystem2d class for which the streamplot schould be plotted
        * startx - the least x-value to be drawn
        * starty - the least y-value to be drawn
        * endx - the greatest x-value to be drawn
        * endy - the greatest y-value to be drawn
        * stepx - the distance between streams' start points along the x-axis
        * stepy - the distance between streams' start points along the y-axis
        * canvasName - the id of a canvas element to be used for plotting
        * color - the color of the streams
        * iter_steps - the number of iterations in Euler's method to be performed whilst drawing streams
        * arrowSize - the size the direction arrows of the streams schould have
        * lr - the length of the step in Euler's method to be performed whilst drawing streams
        * zoomstep - how many times the plot should be zoomed in before new stream sources appear
        * trajectoryColor - the color of the long phase space trajectory
        * startTime - the first time value, with which the long phase space trajectory begins
        * endTime - the last time value, at which the long phase space trajectory ends
        * root_search_discretization_x - the number of points in the equilibrium point search starting values' grid by the x-axis. Schould be at least 2
        * root_search_discretization_y - the number of points in the equilibrium point search starting values' grid by the y-axis. Schould be at least 2
        * palette - a legacy parameter that schould not be used
    - Methods:
        * addLongTrajectory(`posx`, `posy`) - computes the points of the long phase space trajectory and stores them in a buffer inside of the object
        * setColor(`color`) - sets the stream's color to `color`
        * streamplot() - draws the streams
        * trajectoryPlot() - plots the long phase space trajectory from the object's buffer
        * equlibriumPlot() - plots the equilibrium points and writes down their types inside of the element, which id was set by the `set_equilibrium_points_output` method.
        * draw() - clears the canvas and draws the streams, the long phase space trajectory and the equilibrium points
        * switchMode() - switches the canvas between the mode in which the plot can be moved by mouse and the mode where clicking the canvas sets the starting point for the long phase space trajectory
        * set_equilibrium_points_output(`div_id`) - sets the div element, into which the equilibrium points' types would be written. If `null` is passed, then the equilibrium points' types would not be written anywhere, but the equilibrium points still would be drawn
3. PlottingCanvas - A wrapper class for the default html canvas that allows to dynamically change the coordinate system. The parameters `min_x`, `min_y`, `max_x` and `max_y` passed into the constructor are the borders of the region that would be plotted and can be changed later by the `update` method.
    - Constructor:
        * canvas_id - The id of the canvas to be used for plotting
        * min_x - the x coordinate of the left border of the region to be plotted
        * min_y - the y coordinate of the bottom border of the region to be plotted
        * max_x - the x coordinate of the right border of the region to be plotted
        * max_y - the y coordinate of the top border of the region to be plotted
    - Methods:
        * set_color(`color`) - set the current color to `color`
        * get_color() - returns an object with fields `fill` for the current fill color and `stroke` for the current stroke color
        * beginPath() - Starts a new path by emptying the list of sub-paths. Call this method when you want to create a new path. The same as the `beginPath` metod of the CanvasRenderingContext2D class
        * closePath() - Causes the point of the pen to move back to the start of the current sub-path. The same as `closePath` metod of the CanvasRenderingContext2D class
        * fill() - Fills the current sub-paths with the current fill style. The same as `fill` metod of the CanvasRenderingContext2D class
        * stroke() - Strokes the current sub-paths with the current stroke style. The same as `stroke` metod of the CanvasRenderingContext2D class
        * moveTo(`x`, `y`) - Moves the starting point of a new sub-path to the (`x`, `y`) coordinates. The same as `moveTo` metod of the CanvasRenderingContext2D class
        * lineTo(`x`, `y`) - Connects the last point in the current sub-path to the specified (`x`, `y`) coordinates with a straight line. The same as `lineTo` metod of the CanvasRenderingContext2D class
        * addDot(`x`, `y`) - adds a big dot at the coordinates (`x`, `y`) drawn with the current color
        * clear() - clear the canvas
        * drawArrow(`curx`, `cury`, `dx`, `dy`) - draws an arrow starting from (`curx`, `cury`) and ending at (`curx` + `dx`, `cury` + `dy`) with the current color
        * update(`min_x`, `min_y`, `max_x`, `max_y`) - change the borders of the region that would be plotted that were set in the constructor or by the previous call of this method


### Functions:
1. meshgrid(`x_arr`, `y_arr`) - Similar to numpy.meshgrid. Takes the arrays `x_arr` and `y_arr` as input, returns two matrices sized as `x_arr.length` rows by `y_arr.length` columns, all rows of the first matrix are copies of `x_arr` and all columns of the second matrix are copies of `y_arr`.
2. linspace(`start`, `stop`, `num`) - Returns and array of values that form an arithmetic progression. This array starts with `start`, ends with `stop` and contains `num` values. `num` should be a positive integer greater or equal to 2. Similar to numpy.linspace.