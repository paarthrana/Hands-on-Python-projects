# ✂️ Project 04: Rock Paper Scissors

A command-line Rock Paper Scissors game built using Python. The player competes against the computer, which randomly selects rock, paper, or scissors.

## ✨ Features

- Player input for Rock, Paper, and Scissors.
- Random computer selection.
- Automatic winner detection.
- Tie detection.
- Input validation.
- Separate functions for different game operations.

## 🛠️ Technologies Used

- Python 3
- Random Module

## 📚 Concepts Practiced

- Functions and Modular Programming
- Python Random Module
- Lists
- Conditional Statements (`if`, `elif`, `else`)
- While Loops
- User Input and String Manipulation
- Random Selection (`random.choice()`)
- Main Entry Point (`if __name__ == "__main__"`)

## 📁 Project Structure

```text
04-rock-paper-scissors/
│
├── rock_paper_scissors.py
└── README.md
```

## ▶️ How to Run

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/hands-on-python-projects.git
```

**2. Navigate to the project directory**

```bash
cd hands-on-python-projects/04-rock-paper-scissors
```

**3. Run the program**

```bash
python rock_paper_scissors.py
```

## 💻 Sample Output

```text
Welcome to Rock, Paper, Scissors!

Enter your choice (rock, paper, scissors): rock

You chose: rock
Computer chose: scissors

You win!
```

## 🎮 Game Rules

| Player Choice | Computer Choice | Result |
|---|---|---|
| Rock | Scissors | Player Wins |
| Paper | Rock | Player Wins |
| Scissors | Paper | Player Wins |
| Same choices | Same choices | Draw |
| All other combinations | | Computer Wins |

## 🎓 What I Learned

Through this project, I practiced breaking a program into smaller reusable functions, using lists to store choices, generating random selections, implementing game logic, and validating user input.

I also revised Python's main entry point and understood how the `__name__ == "__main__"` condition works.

## 🚀 Future Improvements

- Add player and computer score tracking.
- Add a draw counter.
- Implement multiple rounds.
- Add replay functionality.
- Display a final scoreboard.

---

**Project Status:** Completed (Version 1.0) ✅

**Part of:** Hands-On Python Projects 🐍