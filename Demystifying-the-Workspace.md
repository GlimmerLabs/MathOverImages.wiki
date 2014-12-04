MIST's GUI (the workspace) is made up of many parts and uses over 25 javascript files to function. Here we'll try and break that down and look at how the GUI functions. 

# Shapes, Groups, Layers, and Stages
The GUI is written in [KineticJS](http://kineticjs.com/). This JavaScript library make it easier to interact with the HTML5 canvas element. You can draw rectangles, circles, text, etc.; group these elements together, and even drag them around or have them animate. Please read KineticJS's [wiki page](https://github.com/ericdrowell/KineticJS/wiki). They give a good description of how their framework is set up and the hierarchy of nodes. 

## Global Variables and Functions
One of the most important files to the system is the global variables file, `mist-gui-globalVariables.js`. This contains the width and height of objects, fonts, font sizes, colors, names of values and functions, booleans, and finally all of the layers in the stage. The width of the stage is stored in a separate file, `mist-gui-width-var.js`.

`mist-gui-predicates.js` contains (you guessed it) all of the predicate functions for the system.

`mist-gui-utilityFunctions.js` contains various utility functions.

`mist-gui-constructors.js` contains the functions that create or add to the workspace functions, values, outlets, lines, editable text, and menu tweens. 

### Layers

* The line layer holds connecting lines between nodes in the work area.
* The menu layer holds the buttons that users can click on to drag a new node into the work area.
* The menuButton layer holds the super buttons that are used to expand the menus.
* The menuArrowLayer holds the arrows for the scrolling menus. 
* The menuControlLayer contains the buttons to save/open/reset the workspace
* The toolboxLayer holds the draggable toolbox
* The work layer holds all active nodes that are either connected or available to be connected.
* The border layer stores static elements of the page such as dividing lines.
* The funBar layer contains the elements of the funBar at the bottom of the screen.
* The drag layer holds nodes while they are being moved about the workspace.
* The text layer hold the editable text boxes for constant values and function text.
* The labelLayer contains informative labels that appear on mouseover
* The screenLayer contains pop-up windows for meta events
* The renderLayer contains the large rendered canvas when saving an image.

## Initialize stage
To begin working, we need to initialize our stage. This function is written in `mist-gui-initializeStage.js`. It grabs our canvas elements, adds all of the layers to the stage (in a particular order), and sets up an event listener (we'll discuss these later). 

### Make _______
The next step is to create the basic elements that are always in the workspace: the menu, the function bar, and the tool box. 

#### Make Menu
In `mist-gui-makeMenu.js` the borders, menu buttons, and menu items (functions and values) are created and added to the stage in the appropriate layer.

For example, the "valuesButton" ('add a value') is a group that contains an outer rectangle, a representation of a value, and text. Later on, we'll set up an event listener that performs a series of actions whenever the group 'valuesButton' is clicked on.

#### Make Toolbox
In `mist-gui-makeToolbox.js` the draggable toolbox is created and added to the toolboxLayer. The toolbox allows the user to switch between the work tool, line tool, and delete tool, as well as undo and redo actions. 

#### Make Function Bar
At the bottom of the workspace is the function bar. Here the user can see (at least a portion of) the expression of the image they've created and can also save their image. In `mist-gui-makeFunctionBar.js` the function bar is created and added to the funBarLayer. 

#### Make Labels
Whenever a user hover over a menu or toolbox item in the workspace, and tags are turned on, a label describing that item appears. Functions to create these labels are in `mist-gui-makeLabels.js`.

***

Once our infrastructure is created, we are ready to start interacting with the workspace.

# Interactions
[forthcoming]
## Dragging From the Menu
## Making Connections
## Previewing Images
## Undo/Redo