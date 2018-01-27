# Grids

## Language Reference Manual

### Commands:

1. Create: Creates an object.
   * Window(x, y): Object that takes care of window operations. Makes a window of width x and height y.
   * Grid(x, y): Object that takes care of grid operations. Makes a grid consisting of x * y blocks.
   * Sprite(“name”, x, y): Object that handles sprite operations. Makes a Sprite of width x and height y.
   * Controller: Object that handles game logic.
   * Draw(“sprite1”, “sprite2”): Object that handles the drawing of sprites. Player 1 is sprite1 and player 2 is sprite2.

2. Add WinPos((x,y), (x,y), (x,y) (x,y)): Adds winning position on grid. 
   * Example: “Add WinPos((0,0), (0,1), (0,2))” would make the leftmost column into a winning line for a tic-tac-toe game. 
   * This method can take 2, 3 or 4 coordinates.

3. Start: Starts the game.

### Language information:

For a program to work it has to be written in a certain order:
1. Create a window, grid and sprite. The window and grid objects are needed for the controller, and the sprites for the draw object.
2. Add winning positions, they are also needed for the controller.
3. Create a Controller object to handle input.
4. Create a Draw object to handle the player sprites.
5. Finally run the Start command to begin the program.

Note: Images are recommended to be in the same folder as the grids.py file that way the only thing needed when creating a Sprite or Draw object is the image name. If they are not in that folder the image path is required for the program to work.

## Language Development

### Translator Architecture:

  First and foremost, code is written in Grids. This code is then passed to the lexer in the grids.py file, where the code is tokenized. After tokenization is successful the parser comes into play (also located in the grids.py file). The parser makes sure the grammar rules are followed and takes the data from the commands. That data is used to run the intermediate python code. The main component of the intermediate code is the controller.py file which brings everything together (for more details about this read the intermediate code section).

### Interfaces between the modules:
The source project contains a file named ‘grids.py’ which includes all of Grids programming language architecture. When code is written, functions inside the Controller class are executed.
The logic behind the intermediate code centers around the Controller class. The Controller class is responsible for bringing together all the different classes, such as Window, Grid, & Draw in order to execute the game according to the way it was programmed. 
	The Window class creates the game’s window. Its constructor requires window name and size specifications. 
	The Grid class creates the game’s environmental grid. Each game object (sprite) can be positioned in any grid coordinate. For example, a 3x3 grid only has 9 different coordinates. Therefore, game objects can be created and positioned only in those coordinates. Typically, complex games like Super Mario Bros. would require bigger grid sizes. Each grid cell holds information about every sprite drawn on it.  
	The Draw class is in charge of drawing all the game objects. To draw something, the programmer must specify the sprite to be drawn, as well as its position and its anchor. The position must be one that exists within the current grid. The anchor refers to the point inside the grid cell in which the sprite will be drawn. The positions are ‘n’, ‘s’, ‘e’, ‘w’, ‘ne’, ‘nw’, ‘se’, ‘sw’, ‘ce’, ‘cw’, & ‘center’ for north, south, east, west, north east, north west, south east, south west, center east, center west and center respectively. Every time a sprite is drawn, its information is stored inside the proper grid cell. When a sprite is erased, its information is removed from the grid cell array of gameobjects.
	The Sprite class defines each game object in the game. It consists primarily of the name of the game object, its image path (file location of the image), its size, and the anchor. The anchor refers to the pivot point of the game object. Specifically, the point of origin where the image is drawn. This would be convenient in situations where the sprite’s size is bigger than the grid cell size. 
	The Action class handles user input. It consists of functions that return a boolean that defines whether a key or mouse event occurred. 

### Software development environment 

  Grids was developed using JetBrain’s Pycharm: a Python IDE, using Python 3.6. The parsing tool used was PLY, which is an implementation of lex and yacc. 

### Test methodology 
  Each module was individually tested to ensure that each of them worked as expected on their own. Then modules started to be tested together to see how they would perform when interacting between each other. Once modules interacted successfully with each other, they were implemented and tested with the lexer and parser. Finally once everything was running smoothly simple games like tic-tac-toe were created to ensure the output ran correctly and as expected.

Example: 

*  Create Window(500, 500)
*  Create Grid(3,3)
*  Create Sprite(x.png, 150, 150)
*  Create Sprite(o.png, 150, 150)
*  Add WinPos((0,0), (0,1), (0,2)) 
*  Add WinPos((1,0), (1,1), (1,2))
*  Add WinPos((2,0), (2,1), (2,2)) 
*  Add WinPos((0,0), (1,0), (2,0))
*  Add WinPos((0,1), (1,1), (2,1))
*  Add WinPos((0,2), (1,2), (2,2))
*  Add WinPos((0,0), (1,1), (2,2))
*  Add WinPos((0,2), (1,1), (2,0))
*  Create Controller
*  Create Draw(x.png, o.png)
*  Start

This code will create a tic-tac-toe game in a window.

