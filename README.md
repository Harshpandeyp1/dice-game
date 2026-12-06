## 🎮 Game Preview

![Dice Game Screenshot](game.png.png)

# 🎲 Dice Game

A simple and interactive dice game built with **React.js** and **styled-components**. Select a number between 1 and 6, roll the dice, and earn points for every matching guess.

![Dice Game Preview](./game.png.png)

## ✨ Features

- **Number Selection (1–6):** Pick a target number before each roll.
- **Interactive Dice Roll:** Generates a random dice face (`dice_1.png` – `dice_6.png`) on click.
- **Live Score Tracking:** Adds the rolled number to your total score on a match, or deducts **2 points** on a mismatch.
- **Input Validation & Error Handling:** Alerts the player if they attempt to roll without selecting a number first.
- **Reset Score:** One-click score reset to start fresh at any time.
- **Toggleable Rules:** Show or hide the game instructions directly on the gameplay screen.

## 🛠️ Tech Stack

- **Frontend:** React.js (Vite)
- **Styling:** styled-components & CSS3
- **Language:** JavaScript (ES6+)

## 📁 Project Structure

```text
dice-game/
├── Startgame.jsx        # Landing screen ("DICE GAME" + Play Now button)
├── Gameplay.jsx         # Main game container managing state and game logic
├── Numberselector.jsx   # 1–6 number picker with active selection state
├── Rolldice.jsx         # Interactive dice roller and rules toggle
├── Totalscore.jsx       # Scoreboard display
├── rules.jsx            # Collapsible how-to-play instructions
├── Button.js            # Reusable styled button components
├── App.jsx              # Root component switching between Start and Gameplay views
├── main.jsx             # React DOM entry point
├── game.png.png         # Preview screenshot
├── dices.png            # Landing screen hero image
├── dice_1.png - 6.png   # Dice face assets
├── index.html
└── package.json
