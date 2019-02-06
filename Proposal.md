Set

Rules
The object of each round of Set is to find a ‘set’ of three cards from twelve face up cards. Each card has four features (color, symbol, number and shading). In a proper ‘set’ of three cards, for each feature, all three cards have the same variation of the feature, or different variations of the feature. The variations of each feature are as follows:
1.	Color: red, green, or blue. 
2.	Symbol: ovals, squiggles, or diamonds. 
3.	Number: one, two, or three symbols. 
4.	Shading: solid, open, or striped. 
In the example below, a set can have the same color for each card (green), the same symbol (diamond), a different number on each, and different shading for each. 
![](https://amiealbrecht.files.wordpress.com/2016/05/set-cards-01.jpg?w=349&h=156)
Functionality & MVP
In Set, users will be able to:
•	 Select three cards they would like to submit as potential sets.
•	 Select squares to be alive in the initial state
•	 Choose from preset demo initial states
•	 Toggle between square, triangular and hexagonal grids with corresponding rule sets
In addition, this project will include:
•	 An About modal describing the rules of the game
•	 A production README

Wireframes
This app will consist of a single screen with a game board, an About modal, and links to my GitHub and LinkedIn accounts. On the left of the board will be a button to click in order to read the rules.

Architecture and Technologies
This project will be implemented with the following technologies:
•	JavaScript for game logic,
•	Canvas for effects rendering,
•	Webpack to bundle js files.
This project will have an entry file, a board.js file to manage the three by four grid of face up cards, and a game.js file that handle game setup and logic (populating the board and evaluating whether a user’s selection is a legitimate set).

Implementation Timeline
Day 1: Get webpack running. Write a basic entry file.
Day 2: Write board.js.
Day 3: Style the board. Add animations, like a moving dotted line border on selected cards. 

Bonus
Miniatures of previous sets displayed next to the board.


