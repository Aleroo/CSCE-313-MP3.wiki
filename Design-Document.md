# Purpose  
The purpose of this project is meant for the user to be able to understand the amount of calories that he/she is consuming in a meal. The design will be a multi-stage process carried out by a team of five in order to be prepared to have working code every Tuesday for submission. The submissions will be broken down into four steps (Design document and XML design, User interface code, Core algorithm implementation, Final version) which will require the five people in the team to work on together. This Android app will display the calories of a meal which will be created by the user. The Android app will reset each time the user opens up a new session in order to retrieve the meal once again. Again the project will be designed as a team effort.  
### Project Description  
This project combines three main computing topics. Namely, designing artificial intelligence, host-server communication over a network, and designing user friendly GUI interfaces. The game itself is called [Breakthrough (click for more info)](https://en.wikipedia.org/wiki/Breakthrough_(board_game)) and is similar to chess but with a much more limited scope. For the sake of convenience, the socket programming and network communication will be done in a UNIX environment. The game mechanics as well as the AI engine will be coded in C++ while the GUI will be designed using Java. 

###Design Of The Board

![My Unicorn](http://tplay.org/img/Breakthrough.png).

# High Level Entities

This project is divided into three separate parts (game mechanics, AI, server). The first part we will be working on will be the game mechanics and will ensure that the basic rules of the game are implemented. The second part will be to create a server in order for two players to be able to play against each other with using two computers. Finally the last part will be to implement an AI so that a human could play against a computer or two computers could play against each other.

1. Game mechanics -  
The first step in creating this game is to design the game play mechanics. Namely, how the board will be represented, how the game is ended, when the game is ended, allowed moves and board states, etc. 

2. AI engine -  
Next an AI can be designed to test the design on a local machine before implementing the network functionality.  The game will have three different difficulty modes (Easy,Medium,Hard) when playing vs the AI.

3. Server -  
In order to test the AI against other groups, we will all adopt a standard set of client-server protocols outlined in the project assignment and in low-level design below.   

4. GUI client -  
A simple GUI client will be designed in java to run the game and connect to a server via telnet to play other team's AIs.

The server will operate as follows: 
![](https://github.tamu.edu/github-enterprise-assets/0000/1362/0000/0448/93169dd2-70f7-11e5-9825-440ca8f5a348.png)

# Low Level Design
1. Game Mechanics-  
 The design starts with the individual pieces. A PIECE will be responsible for knowing its position, the valid moves it can make, and what team it is on. A BOARD object will be used primarily for display purposes, so all of the mechanics will be implemented in another class called GAMEPLAY. The game mechanics are responsible for a number of the main game components.  
 *  board and game state representation
 *  operators  
 *  operator legality (is a certain move allowed?)  
 *  move: once a move is made, update the board.  
 *  termination condition detection   
 *  undo  
 *  show next possible positions  
 *  game result report (win/lose/draw)  

2. AI-   
 Initially the AI will select a move at random. Once the game mechanics have been implemented, the AI design will be extended to making "intelligent" moves. The AI will survey each available move and based on a function (still to be determined) will assign a value to each move. A min-max tree will be used to find the ideal move from the list of all possible. After a min-max tree has been implemented, alpha-beta pruning will be used to make the search more efficient and the AI more difficult.   
The initial function for assigning values to possible moves will take into consideration, friendly pieces defending the space, enemy pieces attacking or occupying space, proximity to center, and proximity to enemy's home line.
 
3. Server-  
The server will be running the same source code as the client. Therefore, we can run the server by either running the executable game in another instance, or by forking off a process on the client side.  
The client will used the following syntax to communicate with the server.  

 _statement	::= password | command | move | comment  
  password	::= arbitrary string  
  command         ::= EXIT | DISPLAY| UNDO | HUMAN-AI difficulty |AI-AI server port password my-difficulty   opponent-difficulty  
  move	::= column row move-dir  
  move-dir	::= FWD | LEFT | RIGHT  
  difficulty	::= EASY | MEDIUM | HARD  
  my-difficulty	::= difficulty  
  opponent-difficulty	::= difficulty  
  comment	::= ; *  
  column	::= a | b | c | d | e | f | g  
  row	::= 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8  
  server	::= IP address or hostname  
  port	::= positive integer_ 

The server will respond with an acknowledgement of the form:  
_ack	::= PASSWORD | WELCOME | OK | move | ILLEGAL | comment_

Telnet will be used as the protocol to communicate between host and server. All the commands and acknowledgements will be sent as ASCII plain text. ![](https://github.tamu.edu/github-enterprise-assets/0000/1362/0000/0431/38cfad7a-6dee-11e5-9d1a-259638c45c6b.png)

# Benefits, Assumptions, Risks
### Benefits
This project will be very beneficial as it will expose us to the very important concepts of Artificial Intelligence and Machine learning. Using java to design the GUI interface for the stand-alone application that will connect to the server, will be much more easier than using C++ . Using the Unix environment will make socket programming more convenient. Our knowledge of grammar and parsers from project 1 should make this grammar easy to implement as it is through a simple ASCII text where the commands are pretty simple.
### Assumptions 
It is assumed that the server can either play with a human player or when the human requests, it can also connect to another server and play AI vs. AI. Also for the board game we are to assume that the client always plays first with 'O' and the computer responds to the move with a 'X'. We are assuming both the client and server are telnet compatible. Most machines have telnet already installed and the client and server we will be using from TAMU satisfy these requirements. Even though telnet is being used, we are assuming no one will try to hack our game.  
### Risks
A large security risk arises with the use of Telnet and a static port for communication. Before printing any responses, we should check these are printable characters and within the range of the input buffer. User input should always be regarded as untrusted. We must design the grammar to limit the user input and its impact on the server. For example "FWD FWD FWD a3" should be an invalid command and not jump the player 3 spaces forward in one turn. In addition to security risks, implementing game mechanics can be challenging and risky, as we have to take into consideration every possible move from the computer. Any illegal move might lead the program to crash or might just keep the program running with the faulty move. 
