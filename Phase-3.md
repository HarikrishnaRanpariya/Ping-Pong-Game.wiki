# # **Phase 3 – Develop a ping pong game logic using mouse**
***


## **Description:**
Main objective of the third phase is to design GUI based single player ping pong game logic which can be play using mouse. This phase has no hardware implementation as all the hardware implementation is done in the first phase. For achieving our game implementation, we need to understand over all architecture of the game. By understanding the architecture, we can have an idea about the number of processes we will need to run the game. We will also be planning how these processes communicate with each other and update the screen to show collaborative effect to the user.

## **Software Implementation:**
This phase is divided into three sub parts. The first part is to define game protocols and design software architecture of the game. We have designed three graphical objects using GTK+ tool kit library functions: one ball and two moving paddles (one for the user and another one for the computer). Later we have designed and implemented final game logic by combining all logic from the second phase where we developed the code to track the mouse position in the game screen and adding functions on top of that. We have used keyboard and mouse interface to control the game. The game consists of three level. In each level, speed of the ball will increase and with the increase in the speed of the ball level of difficulties also increases for the user playing the game. Also, at the end of the each and every game it display that user won the game or lose the game.

## **Outcomes:**
In short, outcome of the third phase was a complete GUI based one player Ping Pong game. Once game starts, user can use mouse to move user paddle vertically to hit the moving ball. If user can successfully hit ball using paddle three times then game will congratulate user and switch to next level. In each and every level speed of the moving ball will increase. At last, if user can complete all the three levels without missing a ball, user will win the game and screen will display congratulations message to the user.
