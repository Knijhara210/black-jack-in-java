# 🃏 Blackjack Game – Java

## About the Project

This is a simple graphical Blackjack game developed using Java. The game allows a player to play Blackjack against a computer-controlled dealer.

The project uses **Java Swing** for the graphical user interface (GUI) and Java AWT for graphics and event handling.

The objective is to get a hand value as close to 21 as possible without exceeding it, while beating the dealer's score.

## Features

- Graphical user interface using Java Swing.
- Standard 52-card deck.
- Random card shuffling.
- Player and dealer hands.
- **Hit:** Draw another card.
- **Stay:** End your turn and allow the dealer to play.
- Automatic Ace value adjustment.
- Automatic winner determination.
- Card images displayed on the game window.

## Technologies Used

- **Language:** Java
- **GUI:** Java Swing
- **Graphics and Events:** Java AWT
- **Collections:** ArrayList
- **Randomization:** Random class

## Project Structure

```text
Blackjack/
├── App.java
├── BlackJack.java
├── cards/
│   ├── BACK.png
│   ├── A-C.png
│   ├── A-D.png
│   └── ... (remaining card images)
└── README.md
```

**Note:** The `cards` folder must contain the card images used by the game. Image filenames must match the naming convention used in the code.

## How to Play

1. Run the application.
2. The game window opens with cards dealt to the player and dealer.
3. The player starts with two cards.
4. Choose one of the following actions:
   - **Hit:** Draw another card.
   - **Stay:** Stop drawing cards and let the dealer play.
5. The dealer draws cards until reaching a score of at least 17.
6. The game compares both scores and displays the result.

## Blackjack Rules

- Number cards (2–10) have their face value.
- Jack, Queen and King have a value of 10.
- Ace initially has a value of 11.
- If the total exceeds 21, an Ace's value is reduced from 11 to 1.
- A hand exceeding 21 results in a loss.
- The player with the higher score, without exceeding 21, wins.
- Equal scores result in a tie.

## How to Run the Project

### Prerequisites

- Java Development Kit (JDK) installed.
- A Java-compatible IDE or terminal.

### Steps

1. Open the project folder in your terminal or IDE.
2. Make sure the `cards` folder is present in the project directory and contains all required images.
3. Compile the Java files:

```bash
javac App.java BlackJack.java
```

4. Run the application:

```bash
java App
```

## Java Concepts Used

- **Classes and Objects:** The game is organized into `App`, `BlackJack`, and an inner `Card` class.
- **Collections:** `ArrayList` stores the deck and player/dealer hands.
- **Event Handling:** `ActionListener` handles the Hit and Stay button clicks.
- **GUI Programming:** `JFrame`, `JPanel`, and `JButton` create the interface.
- **Randomization:** `Random` is used to shuffle the deck.
- **Loops and Conditional Statements:** Used for deck creation, dealer turns, Ace adjustment, and winner determination.
- **Methods:** Separate methods build and shuffle the deck and adjust Ace values.

## Future Improvements

- Add a Restart Game option.
- Add score tracking across multiple rounds.
- Improve the graphical interface.
- Add betting and virtual chips.
- Add sound effects.
- Add multiplayer functionality.

## Author

Keshav Nijhara 

## License

This project is created for educational and learning purposes.
