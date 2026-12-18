# Library Management System — Python OOP

A small command-line-oriented library management project built with Python classes and CSV file storage. It demonstrates basic object-oriented programming, collection management, and persistence.

## Features

- Represent books with a `Book` class.
- Manage a collection with `LibraryManager`.
- Add a book and prevent duplicate names (case-insensitive).
- Search for a book by name.
- Remove a book by name.
- Display all books.
- Load existing records from `books.csv` when the manager is initialized.
- Save changes to `books.csv` after adding or removing a book.

## Concepts demonstrated

- Classes and objects
- Encapsulation of book-management operations
- Lists and iteration
- Conditional logic and input validation for book names
- CSV file reading and writing
- Basic exception handling for missing or inaccessible CSV files

## Project structure

```text
.
├── main.py       # Book and LibraryManager classes plus sample demo operations
├── books.csv     # Created/updated when the program saves library data
└── README.md
```

## Run locally

1. Install Python 3.
2. Clone the repository and open its directory.
3. Run:

```bash
python main.py
```

The current `main.py` runs a set of sample add, display, search, and remove operations when executed. It is **not yet an interactive menu-driven application**. The manager uses `books.csv` in the current working directory for persistence; if the file is missing, it starts with an empty collection.

## Example: use the manager

The class can also be used directly from Python:

```python
from main import LibraryManager

library = LibraryManager()
library.add_book("The Hobbit", "J. R. R. Tolkien", 1937)
library.search_book("The Hobbit")
library.display_all()
library.remove_book("The Hobbit")
```

Note: importing `main.py` currently also runs its sample demo operations because those statements are at module level. Move the demo into an `if __name__ == "__main__":` block before using the module as an importable component.

## Current limitations

- There is no interactive menu yet.
- Validation currently focuses on the book name; author and publication date are not fully validated.
- Book names are used as the duplicate check, so different editions with the same title cannot be stored separately.
- The CSV path is relative to the current working directory.

## Possible next improvements

- Put sample operations behind an `if __name__ == "__main__":` guard.
- Add a menu-driven interface.
- Validate author and publication date.
- Support unique book IDs or edition details.
- Add automated tests for add, search, remove, and CSV persistence.

## Author

Nikhil Kumar
