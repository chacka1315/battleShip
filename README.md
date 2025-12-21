# Battleship Game ( Bataille Navale) 🚢
A Battleship game implemented in JavaScript, developed as part of the JavaScript curriculum of The Odin Project. This project solidified my understanding of Test‑Driven Development (TDD), modular architecture, and interactive game logic. 
The Odin Project

## 🚀 Overview
This application recreates the classic game Battleship, where a human player competes against the computer by placing ships on a grid and taking turns attacking each other’s board.
The project emphasizes clean code architecture with factories/classes for core logic, isolation of logic from DOM, and unit tests using Jest to validate behavior before rendering. 

## ✨ Features
- Ship objects with length, hit tracking, and sunk detection
- Gameboard that accepts attacks, records misses, and tracks ship states
- Player objects (human & computer) with separate gameboards
- Turn‑based gameplay where players select coordinates to attack
- Computer opponent that generates legal random moves
- Interactive board in the browser to display hits/misses and ship placement
- Game end detection when all ships are sunk

## 🧱 Built With
1. Core
- JavaScript (ES6+) — DOM generation, game logic and interaction
- CSS — rendering the gameboard and UI

2. Testing & Development
- Jest — for automated unit testing
- Factory pattern / classes — for clean, modular design
- Separation of logic and DOM rendering — game logic is testable independently from UI

## 🕹️ Play now! | Non-responsive
Open the site and click on NEW GAME button
[Show the webpage (Voir le site)](https://chacka1315.github.io/battleShip/)


## 📁 Project Structure
```
battleShip/
├── README.md                    # Project documentation
├── webpack.*.jscommon.js        # Webpack config
├── src/
│   ├── index.js                 # Entry point
│   ├── template.html            # HTML template
│   ├── styles.css               # Styling
│   ├── ship.js                  # Ship class
│   ├── ship.test.js             # Ship unit tests
│   ├── gameboard.js             # Gameboard logic
│   ├── gameboard.test.js        # Gameboard unit tests
│   ├── player.js                # Player class
│   ├── fillBoard.js             # Board initialization / placement helpers
│   ├── boardRender.js           # Render gameboard to DOM
│   └── DOMHandler.js            # DOM interaction & event handlers
└── .git/                        # Git metadata
```


## 🚀 Possible Improvements
- Add drag‑and‑drop ship placement
- Improve AI strategy for the computer player
- Add animations, sounds or visual feedback
- Enhance responsiveness on mobile devices

## 🏁 Conclusion
The Battleship project was a milestone in understanding TDD, modular architecture, and game logic in JavaScript. It strengthened my ability to design testable, maintainable code and to handle interactive user experiences in the browser.
