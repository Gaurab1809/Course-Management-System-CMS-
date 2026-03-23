<!-- Logo -->
<p align="center">
  <img src="CMS_Logo.png" alt="CMS Logo" width="1100"/>
</p>

<!-- Title Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&text=%F0%9F%93%9D%20Course%20Management%20System%20(CMS)&fontSize=36&width=1200&height=150&color=0:FFA500,100:FF4500" width="100%"/>
</p>

<h3 align="center">
  <b style="color:purple;">🎓 Manage Courses and Student Enrollment Efficiently</b>
</h3>

<h3 align="center">
  <b>💻 Console-based C++ Project</b>
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Platform-Console-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

<!-- Overview / Abstract Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&text=CMS%20Overview&fontSize=32&width=1200&height=130&color=0:36BCF7,100:0f2027" width="100%">

**Course Management System (CMS)** is a **console-based C++ application** for managing courses and student enrollment.  
It demonstrates **OOP concepts, file handling, and menu-driven programming** to perform operations like adding, updating, deleting, and viewing courses and student data.

The project provides **persistent data storage** using text files and is an **excellent beginner-friendly C++ project** for learning structured programming.  

**Keywords:** C++, Console Application, File Handling, OOP, Course Management, Student Enrollment, Menu-driven Programming.  

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

<!-- Introduction Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&text=CMS%20Introduction&fontSize=32&width=1200&height=130&color=0:FF416C,100:FF4B2B" width="100%">

Managing courses and student enrollments manually can be tedious and error-prone.  
**CMS** provides a **simple, menu-driven interface** to:

- Add, update, delete, and view **courses**  
- Manage **student information**  
- Store data **persistently** using text files  
- Apply **OOP principles** for clean code structure  

This project is ideal for **learning C++ programming, file I/O, and basic project structure**.

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

<!-- Features Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&text=%F0%9F%9A%80%20Features&fontSize=32&width=1200&height=130&color=0:00F260,100:0575E6" width="100%">

- 📚 Add, update, delete, and view **courses**  
- 👩‍🎓 Add and view **student details**  
- 🖥️ Simple **menu-driven console interface**  
- 💾 Persistent storage using **text files**  
- 🏗️ Demonstrates **OOP principles**: classes, objects, encapsulation  
- ✅ Beginner-friendly for practicing **C++ and file handling**  

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

<!-- Getting Started Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&text=%F0%9F%9B%BA%20Getting%20Started&fontSize=32&width=1200&height=130&color=0:FF416C,100:FF4B2B" width="100%">

### Prerequisites
- 💻 **C++ Compiler** (g++, clang++, or MSVC) supporting C++11 or later  
- 🖥️ Terminal / Command Prompt  

### Building / Compilation
1. Clone the repo:

```bash
git clone https://github.com/Gaurab1809/Course-Management-System-CMS-.git
cd Course-Management-System-CMS-
```
Compile the code:
```bash
g++ CMS.cpp -o cms
```
If multiple .cpp files:
```bash
g++ *.cpp -o cms
```
Running the Program
```bash
./cms
```
You will see a menu:

===== Course Management System =====
1. Add Course
2. Update Course
3. Delete Course
4. View Courses
5. Add Student
6. View Students
0. Exit

Select an option and follow prompts.

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%"> 

<!-- Project Structure Banner --> 
<img src="https://capsule-render.vercel.app/api?type=waving&text=%F0%9F%93%9A%20Project%20Structure&fontSize=32&width=1200&height=130&color=0:36BCF7,100:0f2027" width="100%">

```bash
Course-Management-System-CMS-/
├── CMS.cpp              # Main program source file
├── courses.txt          # Stores course data
├── students.txt         # Stores student data
├── Admin_Info/          # (Optional) Admin files
├── Student_Info/        # (Optional) Student details
├── Courses_Info/        # (Optional) Course details
└── README.md            # Documentation
```
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%"> 

<!-- Data Persistence Banner --> 
<img src="https://capsule-render.vercel.app/api?type=waving&text=%F0%9F%93%84%20Data%20Persistence&fontSize=32&width=1200&height=130&color=0:00F260,100:0575E6" width="100%">

All data (courses and students) is stored in text files (courses.txt, students.txt).   
Changes are written immediately to the files, and reloaded on restart.

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%"> 

<!-- Future Enhancements Banner --> 

<img src="https://capsule-render.vercel.app/api?type=waving&text=%F0%9F%94%AE%20Future%20Enhancements&fontSize=32&width=1200&height=130&color=0:00F260,100:0575E6" width="100%">

✅ Improve input validation (avoid duplicates/invalid IDs)  
🔐 Add authentication system for admin actions  
💾 Store data in binary files or SQLite   
📊 Generate reports (students per course, statistics)    
🏗️ Modular code: header (.h) + implementation (.cpp)   
🖥️ Add GUI or web version for usability   
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%"> 

<!-- Contributing Banner --> 
<img src="https://capsule-render.vercel.app/api?type=waving&text=%E2%9C%8A%20Contributing&fontSize=32&width=1200&height=130&color=0:6A82FB,100:FC5C7D" width="100%">

Contributions are welcome! 🎉

1. Fork the repository
2. Create a branch (feature-branch)
3. Commit your changes
4. Push to your fork
5. Open a Pull Request
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

<!-- License Banner --> 
<img src="https://capsule-render.vercel.app/api?type=waving&text=%F0%9F%93%87%20License&fontSize=32&width=1200&height=130&color=0:FF416C,100:FF4B2B" width="100%">

This project is licensed under the MIT License.
You are free to use, modify, and distribute with proper attribution.

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%"> 

<!-- Author Banner --> 

<img src="https://capsule-render.vercel.app/api?type=waving&text=%F0%9F%91%A8%E2%80%8D%F0%9F%92%BB%20Author&fontSize=32&width=1200&height=130&color=0:6A82FB,100:FC5C7D" width="100%">

### A. K. M. Masudur Rahman (Gaurab)

🎓 Department of Computer Science and Engineering (CSE)   
🏫 Bangladesh Army University of Science and Technology (BAUST), Saidpur    
📧 Emaill: akmmasudurrahmangaurab@gmail.com   

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

<!-- Support Banner --> 
<img src="https://capsule-render.vercel.app/api?type=waving&text=%E2%AD%90%20Support&fontSize=32&width=1200&height=130&color=0:FF416C,100:FF4B2B" width="100%">

If you like this project, consider giving it a ⭐ on GitHub!
