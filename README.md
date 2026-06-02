# 🎓 Student Course Registration System

A comprehensive Java console application for managing student course registrations with data persistence and serialization capabilities.

[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![IDE](https://img.shields.io/badge/IDE-IntelliJ_IDEA-blue.svg)](https://www.jetbrains.com/idea/)

> **Project Status**: ✅ Complete | **Development Time**: 3 weeks | **Complexity**: Advanced OOP

## 🧠 Project Overview
This project simulates a basic course registration system. It allows users to register students, create courses, enroll students in courses, and view enrollment data through a console menu interface.

---

## ✅ Features

### 1. Student and Course Classes

The system includes two core classes:

- **Student**
    - `ID` (String)
    - `Name` (String)
    - `registeredCourses` (ArrayList)

- **Course**
    - `Code` (String)
    - `Title` (String)
    - `Instructor` (String)

---

### 2. Data Structures

To manage the data, the following structures are used:

- `ArrayList<Student>` – stores all registered students
- `ArrayList<Course>` – stores all available courses
---

### 3. Console Menu Functionalities

The application provides the following menu options:

- **Register a Student**  
  Adds a new student to the student list.

- **Add a Course**  
  Adds a new course to the master course list.

- **Enroll Student in a Course**  
  Enrolls a student in a selected course using the student ID and course code.  
  Prevents duplicate registrations.

- **View All Courses of a Student**  
  Displays all courses a specific student is registered in.

- **View All Students in a Course**  
  Displays a list of all students enrolled in a specific course.

- **Save Data**  
  Save data by using serialization.

- **Load Data**  
  Load data by using serialization.

- **Exit**
  Ends the program.

---

## 🚀 Getting Started

### Prerequisites
- Java 17 or higher
- IntelliJ IDEA (recommended) or any Java IDE

### Running the Application
1. Clone this repository
2. Open the project in your IDE
3. Run the `Main.java` file
4. Follow the console menu prompts

## 🛠️ Technical Implementation

### Core Concepts Demonstrated
- **Object-Oriented Design**: Proper class separation and encapsulation
- **Data Persistence**: File-based serialization for data storage
- **Collections Framework**: ArrayList for dynamic data management
- **Exception Handling**: Input validation and error management
- **Menu-Driven Interface**: User-friendly console navigation

### Architecture
```
src/
├── Main.java              # Entry point and menu system
├── Student.java           # Student entity class
├── Course.java            # Course entity class
└── RegistrationManager.java # Business logic handler
```

## 📊 Features in Detail

### Data Validation
- Prevents duplicate student IDs
- Validates course codes
- Handles enrollment conflicts

### Persistence Layer
- Automatic data serialization
- Error recovery for corrupted files
- Cross-session data retention

## 🔍 Code Quality Features
- Clean, readable code structure
- Comprehensive error handling
- Modular design for easy maintenance
- Input validation for robust operation

## 🎯 Learning Outcomes
This project demonstrates proficiency in:
- Java OOP principles
- File I/O operations
- Data structures and algorithms
- User interface design (console-based)
- Software architecture planning

---

*This project was developed as part of my Java learning journey, showcasing advanced OOP concepts and practical application development skills.*
