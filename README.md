# 🧮 Python Assignment: Terminal Calculator  

## Overview  
Your task is to build a **calculator in Python** that runs in the terminal. This assignment will help you practice **basic Python programming concepts** such as input, output, operators, loops, and functions.  

The assignment has **levels of difficulty**. You should start at *Easy* and work your way up. Each level builds on the previous one.  

---

## 🎯 Learning Goals  
By completing this assignment, you will learn to:  
- Use `input()` and convert strings to numbers.  
- Apply conditionals (`if/elif/else`) to control program flow.  
- Use loops to keep a program running.  
- Organize code with functions.  
- Handle invalid user input safely.  
- (Optional) Build a **Graphical User Interface (GUI)** in Python.  

---

## 📝 Instructions  

### 🟢 Level 1 – Easy: Basic Calculator  
- Ask the user for a **first number**.  
- Ask the user to choose an **operation** (`+`, `-`, `*`, `/`).  
- Ask for a **second number**.  
- Perform the calculation and display the result.  
- The program ends after one calculation.  

---

### 🟡 Level 2 – Medium: Continuous Calculator  
- After showing the result, **ask the user if they want to do another calculation**.  
- Keep the calculator running until the user chooses to exit.  
- Handle errors like dividing by zero.  
- If the user enters something invalid (e.g., letters instead of numbers), show an error message and let them try again.  

---

### 🔵 Level 3 – Hard: Advanced Functions  
- Add more operations, such as:  
  - **Power** (`x^y`)  
  - **Modulo** (`x % y`)  
  - **Square root**  
  - **Factorial** (for whole numbers only)  
- Use a **menu system** to show all available operations.  
- Organize the code into **functions** (e.g., `add()`, `subtract()`, `factorial()`).  

---

### 🔴 Level 4 – Extra Hard: GUI Calculator  
- Create a **Graphical User Interface (GUI)** using `tkinter`.  
- Add buttons for digits (0–9) and operations (+, -, *, /, etc.).  
- Include a display area that shows the current input and result.  
- Make it work like a simple handheld calculator.  

---

## ⚡ Tips  
- Use `float()` for numbers if you want to allow decimals.  
- Use `while True` for continuous mode and `break` to exit.   
- Keep your code clean: write one function for each operation.  

---

## 🚀 Bonus Challenges  
- Add a **calculation history** that stores all previous results and can display them with a command.
- Allow the user to type a full expression (e.g., `5 * (6 - 2)`).  
- Style your GUI with colors and buttons that look like a real calculator.  
