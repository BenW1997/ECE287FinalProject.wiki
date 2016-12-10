![](https://github.com/BenW1997/ECE287FinalProject/blob/master/FullSizeRender.jpg?raw=true)# MineSweeper Implementation on an FPGA Board

## Overview
In this project, we programmed the game of MineSweeper to be run on an an Altera DE2 board.  We used verilog to write it. 

##  **Description(High level)**

This project was an implementation of the game Minesweeper. The bomb locations are set via the switches on the DE2 board, adding 2 on certain tiles depending on which ones you turn on. It uses the WASD keys in order to move a square block which we use as a cursor, and the Ctrl key to simulate a click. If the tile you select contains a bomb, the tile will turn red. Otherwise, the tiles directly to the top, bottom, left, and right may change in color depending on the number of bombs to the top, bottom, left, and right of it. If the tile does not contain the bomb it will turn black. You win when you turn all the tiles possible black tiles black. 

##**Background information**

Minesweeper is a puzzle game based on logical thinking. It has a grid of X rows by Y columns and Z number of bombs. The objective is to find the location of all the bombs. You do this by first clicking on a random tile. This will lead to one of three outcomes, a blank, a number, or a bomb on that tile. Clicking to reveal anything that isn't the bomb correlates to the number of bombs that are around it. Clicking to reveal the bomb, however, causes you to lose the game. Clicking all the tiles with a blank or a number but not a bomb means you complete the objective. 


The project uses a series of if statements to determine the outcome and change in color of the tiles. The tiles start off all green. Black tiles symbolize the tile has been turned and does not contain a bomb. The yellow color symbolizes that there is one bomb directly to the left, right, top, or bottom of the tile. The pink tile symbolizes that there is more than one bomb directly to the left, right, top, or bottom of the tile. The red tile symbolizes was selected and there was a bomb. 

##**Description(Basic)**

This project is a stripped down version of Minesweeper. It is a six by six grid of tiles. The user tries to select all the tiles that don't contain a bomb and avoid all the rest. Neighboring tiles will change in color dependent on the number of tiles containing bombs next to it. 

##**Results**

We initially began the project with just using the DE2 board switches but improved it by using inputs form the PS/2 keyboard. 

##**Conclusion**

This project was very time consuming and repetitive.

##**Pictures**

##**References**

Parth, 
