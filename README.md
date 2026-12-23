# Student Record Management System in C

A menu-driven Student Record Management System developed using C programming. The application uses a **Singly Linked List** to dynamically store and manage student records and a **Makefile** to simplify compilation and build management.

## Features

- **Add Student:** Add new student records with name and marks. Roll numbers are automatically generated.
- **Delete Student:** Delete student records using either roll number or name.
- **Display Records:** Display all student records in a formatted tabular representation.
- **Modify Records:** Update student names or marks using the roll number or name.
- **Sort Records:** Sort student records alphabetically by name or in ascending order of marks.
- **Save Records:** Export student details into a CSV file (`student.csv`).

## Technical Implementation

### 1. Singly Linked List
- Each student record is represented as an individual node.
- Each node contains the student's roll number, name, marks and a pointer to the next node.
- Dynamic memory allocation using `malloc()` is used to create nodes at runtime.
- Linked list operations are implemented for insertion, deletion, traversal and sorting.

### 2. Modular Programming
The application is divided into multiple source files, with individual modules handling specific operations.

| File | Responsibility |
|---|---|
| `main.c` | Main menu and program execution |
| `header.h` | Structure definition and function declarations |
| `stud_add.c` | Adding student records |
| `stud_del.c` | Deleting student records |
| `stud_mod.c` | Modifying student details |
| `stud_show.c` | Displaying student records |
| `stud_sort.c` | Sorting records by name or marks |
| `stud_save.c` | Saving records into a CSV file |
| `Makefile` | Automating compilation and linking |

### 3. Build Automation Using Makefile
- Used Makefile to automate compilation of multiple C source files.
- Utilized wildcard functions to identify source files and generate corresponding object files.
- Implemented separate compilation and linking stages.
- Added a clean target to remove generated object files and executable files.

## Compilation and Execution

### Requirements
- GCC Compiler
- GNU Make
- Linux / Ubuntu environment

### Build the Project

Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
```

Compile the project:

```bash
make
```

Run the application:

```bash
./app
```

Remove generated object files and executable:

```bash
make clean
```

## Technologies Used

- **Programming Language:** C
- **Data Structure:** Singly Linked List
- **Memory Management:** Dynamic Memory Allocation
- **Compiler:** GCC
- **Build Automation:** GNU Make
- **File Handling:** CSV File Operations
- **Development Environment:** Linux (Ubuntu)

## Learning Outcomes

- Practical implementation of linked lists in C.
- Understanding pointers and dynamic memory allocation.
- Developing modular applications using multiple source files.
- Managing compilation and linking using Makefiles.
- Working with file handling and CSV data storage.
