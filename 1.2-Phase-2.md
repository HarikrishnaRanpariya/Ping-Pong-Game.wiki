# **Phase 2 – Create setup for tracking mouse pointer on the game screen**
***


## **Description:**
The second phase of the project involves setting up the environment for tracking the mouse pointer and display the GUI based graphics on the game screen. This phase has no hardware implementation as all the hardware implementation is done in the first phase. For achieving the software implementation, we need to install a few libraries on top of the Xillinux Operating system.

## **Software Implementation:**
This phase is divided into two parts. The first part is setting up the environment for getting the XY-coordinates of the mouse on the game screen. For this purpose, we install Ncurses and its dependent libraries. Ncurses provides the application programming interface for developing the game and provides all the functions required for displaying the window and tracking the cursor. For displaying the object on the game screen, we install GTK+, LibX11-dev and Libgraph-1.0.2. Using these libraries, we have developed an application, which tracks the mouse pointer using the custom object on the game screen.

## **Outcomes:**
The overall outcome of the phase two was successful, where all the required libraries are installed and the code for the application is written. Using XY-coordinates of the mouse pointer we move the position of the object on the game screen. 
Using this basic application, we move forward to create a ping pong game in which we will be requiring two objects on the game screen. One is the sliding paddle which moves along with the mouse either vertically or horizontally. The second object is the ball which can move in any direction without bothering the position of the mouse pointer within the game screen.
