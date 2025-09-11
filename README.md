# Course Management System (CMS)

A console-based **C++ project** for managing courses and student enrollment.  
This project demonstrates **file handling, OOP concepts, and menu-driven programming** to perform essential course operations such as adding, updating, deleting, and viewing data.

---

## Table of Contents

- [Features](#features)  
- [Getting Started](#getting-started)  
  - [Prerequisites](#prerequisites)  
  - [Building / Compilation](#building--compilation)  
  - [Running the Program](#running-the-program)  
- [Usage](#usage)  
- [Project Structure](#project-structure)  
- [Data Persistence](#data-persistence)  
- [Future Enhancements](#future-enhancements)  
- [Contributing](#contributing)  
- [License](#license)  
- [Author](#author)

---

## Features

- Add, update, delete, and view **courses**  
- Manage **students**: add and view student details  
- Simple **menu-driven interface** for easy navigation  
- Persistent storage of courses and students using **text files**  
- Implementation of **OOP principles** (classes, objects, encapsulation)  
- Beginner-friendly project for practicing **C++ and file I/O**  

---

## Getting Started

### Prerequisites

You need the following tools installed on your system:

- **C++ Compiler** (g++, clang++, or MSVC) supporting C++11 or later  
- A terminal or command prompt  

### Building / Compilation

1. Clone the repository:
   git clone https://github.com/Gaurab1809/Course-Management-System-CMS-.git
   cd Course-Management-System-CMS-

Compile the code:

g++ CMS.cpp -o cms

If there are multiple .cpp files, compile them together:

g++ *.cpp -o cms

Running the Program

Run the compiled executable:

./cms

Usage

When the program starts, you’ll see a menu like this:

===== Course Management System =====
1. Add Course
2. Update Course
3. Delete Course
4. View Courses
5. Add Student
6. View Students
0. Exit


Select option: _

Add Course → Enter ID, name, and credit hours to add a new course

Update Course → Modify existing course details

Delete Course → Remove a course by ID

View Courses → Display a list of all available courses

Add Student → Register new student details

View Students → Display stored student data

Project Structure

Course-Management-System-CMS-/

├── CMS.cpp              # Main program source file

├── courses.txt          # Stores course data

├── students.txt         # Stores student data

├── Admin_Info/          # (Optional) Admin-related files

├── Student_Info/        # (Optional) Student details

├── Courses_Info/        # (Optional) Course details

└── README.md            # Documentation file

Data Persistence
All data (courses and students) is stored in text files (courses.txt, students.txt).
When you add or update data, changes are immediately written to these files.
On restart, the program loads data from these files, so your work is never lost.

Future Enhancements

Improve input validation (avoid duplicates, invalid IDs, etc.)

Add authentication system (admin login before modifications)

Store data in binary files or SQLite database instead of plain text

Generate reports (students per course, course statistics, etc.)

Separate code into header (.h) and implementation (.cpp) files for better modularity

Add a GUI interface or web version for usability

Contributing
Contributions are welcome! 🎉

Fork the repository

Create a new branch (feature-branch)

Commit your changes

Push to your fork

Open a Pull Request

License
This project is licensed under the MIT License.
You are free to use, modify, and distribute with proper attribution.

Author
Gaurab1809
GitHub: Gaurab1809
