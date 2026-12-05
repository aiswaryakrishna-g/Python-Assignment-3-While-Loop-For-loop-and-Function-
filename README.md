[READMEpython3.md](https://github.com/user-attachments/files/35918795/READMEpython3.md)
# Python Assignment 3: While Loop, For Loop and Functions

This repository contains my solutions for **Python Fundamentals Assignment 3**, written in a Jupyter Notebook. The assignment covers three core Python concepts: loops with control statements, the `for` loop with `range()`, and user-defined functions.

## Table of Contents

1. [Number Guessing Game (while loop)](#1-number-guessing-game-while-loop)
2. [Multiplication Table Generator (for loop)](#2-multiplication-table-generator-for-loop)
3. [BMI Calculator (function)](#3-bmi-calculator-function)
4. [How to Run](#how-to-run)
5. [Concepts Covered](#concepts-covered)

---

## 1. Number Guessing Game (while loop)

A simple game where the program picks a random number between 1 and 10 and the user has **3 attempts** to guess it.

**How it works**

- `random.randint(1, 10)` generates the secret number.
- A `while` loop keeps the game running while attempts remain.
- `continue` skips the rest of the loop when the guess is out of range, so an invalid guess does not use up an attempt.
- `break` exits the loop as soon as the guess is correct.
- The loop's `else` block runs only if the user runs out of attempts without guessing correctly, and prints "Better luck next time!".

**Sample output**

```
Guess the number (between 1 and 10): 2
Too low. Try again.
Guess the number (between 1 and 10): 15
Your guess is out of range. Please guess a number between 1 and 10.
Guess the number (between 1 and 10): 5
Too high. Try again.
Guess the number (between 1 and 10): 3
Congratulations! You guessed the correct number.
```

## 2. Multiplication Table Generator (for loop)

Prints the multiplication table (1 to 10) for any number entered by the user.

**How it works**

- `input()` reads the number and `int()` converts it to an integer.
- `for i in range(1, 11)` loops through 1 to 10.
- An f-string prints each line in the format `number x i = result`.

**Sample output**

```
Enter the number for which you want the multiplication table: 5
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
...
5 x 10 = 50
```

## 3. BMI Calculator (function)

Calculates Body Mass Index using the formula **BMI = weight (kg) / height (m)²**.

**How it works**

- `calculate_bmi(weight, height)` is a user-defined function that returns the BMI.
- The user's weight and height are read as `float` values.
- The result is displayed rounded to 2 decimal places using `:.2f`.

**Sample output**

```
Enter your weight in kg: 58
Enter your height in meters: 1.62
Your BMI is: 22.10
```

---

## How to Run

1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   ```
2. Open the notebook in Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook
   ```
3. Run each cell in order and enter values when prompted.

**Requirements:** Python 3.x and Jupyter Notebook. No external libraries are needed (`random` is part of the standard library).

## Concepts Covered

| Topic | Concepts |
|-------|----------|
| While loop | `while`, `break`, `continue`, loop `else` |
| For loop | `for`, `range()`, f-strings |
| Functions | `def`, parameters, `return`, calling a function |
| General | `input()`, type conversion (`int`, `float`), `if / elif / else`, the `random` module |

## Author

**Aiswarya Krishna G**
