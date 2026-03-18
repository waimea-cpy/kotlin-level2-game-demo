# Leap Frog Game

by Steve Copley

---

This is a programming project for **NCEA Level 2**, assessed against standard [91896](task/as91896.pdf).

The project is written in the [Kotlin](https://kotlinlang.org) programming language and demonstrates a number of **advanced programming techniques**:
- Modifying data stored in collections
- Storing multi-dimensional data in collections
- Creating functions that use parameters and/or return values
- Using non-trivial string manipulation
- Using additional non-core libraries

** EDIT LIST ABOVE TO MATCH YOUR PROJECT**

---

## Project Files

- Program source code can be found in the [src](src/) folder
- Program test plan is in [test-plan.md](docs/test-plan.md) in the docs folder
- Program test evidence is in [test-results.md](docs/test-results.md) in the docs folder

---

The game rules...

## Leap Frog 🐸

### Game Setup
- A row of 11 squares, numbered 1 to 11 from left to right
- Player 1 places 2 'frogs' (counters) at squares 1 and 2 - they only ever move right
- Player 2 places 2 'frogs' (counters) at squares 10 and 11 - they only ever move left
- Decide who goes first

### Gameplay
- Players take turns - You may not skip your turn
- On your turn you must move one of your frogs using exactly one of the following moves:
    - Hop - move one square forward into the empty square directly ahead
    - Jump - leap over exactly one opponent frog that is directly in front of you, landing in the empty square immediately beyond them
- You may not move backward
- You may not jump over your own frogs
- You may not jump over more than one frog at a time

### Win Condition
- The first player to move one of their frogs past both opponent frogs wins
- If a player has no legal move on their turn, their opponent wins






