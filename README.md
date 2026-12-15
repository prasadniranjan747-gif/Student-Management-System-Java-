Module 02 – Methods, Collections & Exceptions
Student Management System (Java)
A beginner-friendly console application that demonstrates the Module 02 learning objectives.
Features
Add, view, search, update and delete student records.
Uses `ArrayList`, `HashMap` and `HashSet`.
Demonstrates methods, parameters, method overloading and variable scope.
Uses exception handling with `try`, `catch`, `throw` and `throws`.
Saves records to `students.txt` and loads them when the program starts.
Project structure
```text
Module02_Student_Management_System/
├── src/
│   ├── Student.java
│   └── StudentManagementSystem.java
├── .gitignore
└── README.md
```
Requirements
Java JDK 8 or later
Command Prompt / Terminal or an IDE such as IntelliJ IDEA, Eclipse or VS Code
How to run
Open a terminal in the project folder.
Compile the Java files:
`javac -d out src/Student.java src/StudentManagementSystem.java`
Run the application:
`java -cp out StudentManagementSystem`
Follow the menu displayed on the screen. The program creates `students.txt` in the folder from which it is run when records are saved.
Collections used
Collection	Purpose
`ArrayList<Student>`	Stores and displays student objects
`HashMap<Integer, Student>`	Finds a student quickly using the ID
`HashSet<Integer>`	Checks that student IDs are unique
Exception handling used
`try` and `catch` handle invalid input and file errors.
`throw` reports invalid student data and duplicate IDs.
`throws IOException` declares possible file-writing errors.
Example menu
```text
===== STUDENT MANAGEMENT SYSTEM =====
1. Add Student
2. View All Students
3. Search Student
4. Update Student
5. Delete Student
6. Save Records
0. Exit
```
Learning outcome
This project combines Java methods, collections, exception handling and basic file handling in one practical application.
