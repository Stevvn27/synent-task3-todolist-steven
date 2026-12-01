# synent-task3-todolist-steven
# To-Do List Application (CLI)

A menu-driven command-line To-Do List manager built in Python for **Task 3** of the **Synent Technologies Python Development Internship**. This application provides a clean, interactive terminal workflow for organizing daily tasks with reliable input validation and error handling.

## Project Overview
The goal of this task is to demonstrate core Python programming concepts—including data structures (lists/dictionaries), control flow loops, modular functions, and defensive user input handling—through a practical command-line productivity tool.

## Features
- **Add New Tasks:** Quickly add tasks with clear prompts and empty-input validation.
- **View All Tasks:** Displays all current tasks in a clean, numbered list for easy tracking.
- **Delete / Remove Tasks:** Remove completed or unwanted tasks by selecting their task index, protected against out-of-range numbers or non-numeric inputs.
- **Continuous Interactive Menu:** Runs in a user-friendly loop until the user explicitly chooses to exit.
- **Graceful Error Handling:** Prevents crashes from invalid menu selections or unexpected inputs.

## Tech Stack
- **Language:** Python 3.x
- **Interface:** Command-Line Interface (CLI)

## How to Run
1. Download or clone the repository.
2. Run the script in your terminal:
   ```bash
   python todo.py

## Project Structure
```text
synent-task3-todolist-steven/
├── todo.py        # Main CLI application script
└── README.md      # Project documentation
