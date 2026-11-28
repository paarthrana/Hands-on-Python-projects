# Python To-Do List

A simple command-line task manager built with Python. It lets you add, view, complete, and delete tasks. Tasks are saved locally in a JSON file, so they remain available after you close the program.

## Features

- Add new tasks
- View all tasks and their completion status
- Mark tasks as complete
- Delete tasks
- Save tasks automatically in `tasks.json`
- Handle invalid menu choices and task numbers

## Requirements

- Python 3.8 or later
- No third-party packages required

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/python-todo-list.git
cd python-todo-list
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Run the program

```bash
python3 main.py
```

On some Windows installations, use:

```bash
python main.py
```

## Project Structure

```text
python-todo-list/
├── main.py
├── README.md
└── .gitignore
```

`tasks.json` is created automatically when you add or update a task.

## Example

```text
====== PYTHON TO-DO LIST ======
1. View tasks
2. Add a task
3. Mark task as complete
4. Delete a task
5. Exit
Choose an option (1-5): 2
Enter a task: Finish Python practice
Task added successfully.
```

## Concepts Practised

- Variables and data types
- Lists and dictionaries
- Functions
- Loops and conditional statements
- User input and validation
- Reading and writing JSON files
- Exception handling
- Working with file paths using `pathlib`

## Future Improvements

- Add due dates and task priorities
- Add task categories
- Search and filter tasks
- Build a graphical interface
- Add automated tests

## License

This project is available under the MIT License. See [LICENSE](LICENSE).
