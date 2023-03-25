## Technologies Used
The SIMON game was implemented using the following technologies:
* React
* JavaScript (ES6)

## Project Structure
The project consists of the following files and directories:

<img src='https://res.cloudinary.com/dhr35jlbz/image/upload/v1679735038/github/Screenshot_2566-03-25_at_16.03.19_omlzpr.png' width='100' />

* The src/components directory contains all the React components used to create the game's user interface.
* The src/context directory contains the SimonContext provider that manages the game's state using the useReducer hook.
* The src/reducer directory contains the SimonReducer function that defines how the game's state should be updated based on the actions dispatched to it.
* The src/utilities directory contains a single timeout function that is used to delay the execution of certain actions in the game.
* The App.js file serves as the entry point to the game and contains the Simon component that renders the game board and all its components.
