![](https://github.com/BenW1997/ECE287FinalProject/blob/master/FullSizeRender.jpg?raw=true) _MineSweeper Implementation on an FPGA Board_

## Overview
In this project, we programmed the game of MineSweeper to be run on an an Altera DE2 board.  We utilized Verilog to code the program to run it off the DE2 board using a keyboard as an input and VGA display as an output.

# Features

* Included
     6 by 6 grid of square

     Tile indication for bombs around it

     Reset switch

     Switches to put any number of bombs in the field   

* Not included

     Timer 

     Flagging tiles

     Flags left counter

##  **Description**

This project was an implementation of the game Minesweeper. The bomb locations are set via the switches on the DE2 board, adding 2 on certain tiles depending on which ones you turn on. It uses the WASD keys in order to move a square block which we use as a cursor, and the left Ctrl key to simulate a click. If the tile you select contains a bomb, the tile will turn red. Otherwise, the tiles directly to the top, bottom, left, and right may change in color depending on the number of bombs to the top, bottom, left, and right of it. If the tile does not contain the bomb it will turn black. You win when you turn all the tiles possible black tiles black, which some of the blocks on the screen change color to form a smiley face. 

##**Background information**

Minesweeper is a puzzle game based on logical thinking. It has a grid of X rows by Y columns and Z number of bombs. The objective is to find the location of all the bombs. You do this by first clicking on a random tile. This will lead to one of three outcomes, a blank, a number, or a bomb on that tile. Clicking to reveal anything that isn't the bomb correlates to the number of bombs that are around it. Clicking to reveal the bomb, however, causes you to lose the game. Clicking all the tiles with a blank or a number but not a bomb means you complete the objective. 


The project uses logic statements to determine the outcome and change in color of the tiles. The tiles start off all green. Black tiles symbolize the tile has been turned and does not contain a bomb. The yellow color symbolizes that there is one bomb directly to the left, right, top, or bottom of the tile. The purple tile symbolizes that there is more than one bomb directly to the left, right, top, or bottom of the tile. The red tile symbolizes was selected and there was a bomb. 

##**Development Process**

###**VGA**
The first part of our development was figuring out how the VGA worked, we used a VGA module that was modified  by Parth Patel, Ian Baker, and Yi Zhan. It displayed a 1024 by 1280 display, where each coordinate is a pixel.  We discovered that we could not make objects less than 50 pixels in length and width, and objects that had the same priority had to be at least 16 pixels spaced away from each other.  If we did not follow these restrictions, the screen would just not display anything.  We started off creating the game by by making a 6 by 6 grid of squares to start the game off in its initial state. Since this was such a repetitive process we created scripts in Java to print out all the Verilog code needed to make the size of each object and the location of where each object would display on the VGA screen.
![](https://github.com/BenW1997/ECE287FinalProject/blob/master/objectlocation.PNG?raw=true)

Above shows how we coded each location of the object.

Below shows how made the size of object
![](https://github.com/BenW1997/ECE287FinalProject/blob/master/objectlocation.PNG?raw=true)
###**Movement**
After we made all 36 squares in the grid, we made another object to use as a cursor to select the blocks.  With this object we had to add movement to it and we also needed to give it a selector switch. For movement we made an always block that ran off the clock. A counter was set to increase on the clock, and every time the count reached a certain value the block would move either left, right, up or down. Buttons on the DE-2 Board were set to be the inputs to control the four types of movements our cursor could have.  We then made a module [randomGen.v](https://github.com/BenW1997/ECE287FinalProject/blob/master/randomGen.v) that randomly generated bombs throughout the field, with switches  SW[16] - SW[2] each representing 2 bombs, and when flipped up they make the bombs active in the field. 
![](https://github.com/BenW1997/ECE287FinalProject/blob/master/Movement.PNG?raw=true)
 We discovered that we needed a counter value and had to move the cursor based on when that counter value reached a certain level because initially without it our cursor would just disappear when the buttons were pressed for movement. After we got our cursor to be able to move on the screen at a reasonable and visual speed, we added restrictions on each movement so that the cursor could not be moved off the screen.  Later on in the project, we decided to implement the [keyboard.v](https://github.com/BenW1997/ECE287FinalProject/blob/master/keyboard.v) file to control the cursor from a PS2 keyboard instead of the switches on the DE-2 board.  We decided to use the WASD keys, along with the left control key to use as the selector key. 
###**Selecting Boxes**
When we got a moving cursor to work, we worked on selecting boxes and how the board would change.  We initially created only 2 types of boxes that could be selected: ones with bombs, and empty ones.  When an empty box is selected it, the color of it changes from green to black, and when a bomb is selected it changes from green to red.
![](https://github.com/BenW1997/ECE287FinalProject/blob/master/bombcheck_erasebox.PNG?raw=true)

Then we added the feature where if a square is selected, the unselected squares around it will either stay green, change to yellow, or change to purple.  If the square turns yellow, it means that it is touching a bomb that in any of the cardinal directions, and if the square turns purple it means that it is touching at least 2 or more bombs in the cardinal directions. 
![](https://github.com/BenW1997/ECE287FinalProject/blob/master/caution_warning.PNG?raw=true)
###**Changing the color**
Then in our color module, we change the color based on the value of erasebox, caution, warning, and bombAT registers used as inputs, and our declared previously from selecting the boxes. 
![](https://github.com/BenW1997/ECE287FinalProject/blob/master/color.PNG?raw=true)
###**Making the Winning State**
Finally, we added the final state to the game, that tells the player if they won or not. We do this by keeping a tracker of how many boxes we turned. Once that reached a certain value then a smiley face would appear on the screen implying that the game was won, and the player has to reset the game to start a new game.  

##**Results**
We got a fully working and playable implementation of MineSweeper game.  Also with the feature we made of the boxes around a selected box change color depending on if they are touching bombs or not, it makes the player be able to use logic to successfully complete the game.  We initially began the project with just using the DE2 board switches but improved it by using inputs from the PS/2 keyboard. We did not, however, figure out how use a Linear Feedback Shift Register to properly implement the placement of random bombs in our field, instead we just use the switches SW[16]-SW[2] on the DE-2 board to distribute the bombs throughout the field, each switch being flipped up equaling 2 active bombs in the field.

##**Conclusion**

This project required good time management and group communication for it to be completed on time. We also learned that it was important to use all the resources we had like the internet, professors, and our colleagues to figure out how to various things work and how to debug those things.  We did learn that we could use other programming languages like, Java to help us in easily creating many lines of code by just using a for loop and a print statement, and slightly changing the variables values and names.  The project also showed us the difficulty of programming in such a low level language especially since this was our first exposure to Verilog. We spent a while figure out bugs and quirks with our code as well.
Some of the most challenging parts to this project were figuring how the VGA module worked, and how the keyboard module worked. Thankfully, as stated above, we had our colleagues to help us with these two parts. 

##**Video Demo Link**

[Click Here](https://youtu.be/xxoF_MCR6_0)

##**References**

*  VGA Module, the VGA module we used came from [Parth Patel](https://github.com/parthbarca08) for lines 2216 -2238, 2069- 2076, and  3309 -3525 from our [MineSweeper.v](https://github.com/BenW1997/ECE287FinalProject/blob/master/MineSweeper.v) module.

* Keyboard module from [Isaac Steiger]( https://github.com/steigeia) 
     Used for our [keyboard.v](https://github.com/BenW1997/ECE287FinalProject/blob/master/keyboard.v) file