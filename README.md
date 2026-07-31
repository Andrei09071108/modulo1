# Interactive Calculator in Python

**EBAC Data Science — Python Fundamentals**  
**Assessment result: Full marks**

This project is an interactive command-line calculator developed as part of the Python Foundations module in EBAC's Data Science programme. It documents the beginning of my Data Science learning path through a functional application built with core Python concepts.

## Project objective

Build a calculator that accepts user input, performs arithmetic operations, handles invalid cases, stores successful calculations and remains active until the user chooses to exit.

## Features

- Seven arithmetic operations: addition, subtraction, multiplication, division, floor division, modulo and exponentiation
- Numeric input validation with `try` and `except`
- Protection against division and modulo by zero
- Handling of invalid menu options
- Operation history for the current session
- Repeating menu controlled by a `while` loop
- Clear terminal messages in Portuguese

## Concepts demonstrated

| Area | Implementation |
|---|---|
| Input and output | `input()` and `print()` |
| Data types | String handling and conversion to `float` |
| Logic | `if`, `elif` and `else` |
| Repetition | `while` and `for` loops |
| Data structures | Lists and `append()` |
| Error handling | `ValueError`, `ZeroDivisionError` and `OverflowError` |
| Code clarity | Descriptive names, comments and organised notebook sections |

## Project file

- [`projeto_calculadora_interativa.ipynb`](./projeto_calculadora_interativa.ipynb) — documented Jupyter Notebook containing the requirements, algorithm, implementation and recommended test cases.

## How to run

1. Clone this repository:

   ```bash
   git clone https://github.com/Andrei09071108/modulo1.git
   cd modulo1
   ```

2. Open the notebook in Jupyter Notebook, JupyterLab or Visual Studio Code.

3. Run all cells and follow the prompts in the interactive menu.

The calculator uses only the Python standard library. A Jupyter-compatible environment is required to run the notebook.

## Validation

The notebook was checked for valid JSON and Python syntax. The main flows were also tested with successful operations, invalid numeric input, division by zero, an unknown menu option, history display and normal exit.

## Language

The code, notebook explanations and terminal interface are written in Brazilian Portuguese. This README is in English to make the project accessible to an international audience.
