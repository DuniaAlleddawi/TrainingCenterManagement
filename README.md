# 🎓 Training Center Management System

A console-based Java application for managing a training center: **students**, **trainers**, and **courses**. The project is a clean demonstration of core **Object-Oriented Programming** concepts: abstraction, inheritance, interfaces, polymorphism, encapsulation, and aggregation.

![Java](https://img.shields.io/badge/Java-8%2B-orange?logo=openjdk&logoColor=white)
![Type](https://img.shields.io/badge/Type-Console%20App-blue)
![OOP](https://img.shields.io/badge/Concepts-OOP-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📌 Table of Contents

- [Features](#-features)
- [OOP Concepts Demonstrated](#-oop-concepts-demonstrated)
- [Class Diagram](#-class-diagram)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Salary Calculation](#-salary-calculation)
- [Input Validation](#-input-validation)
- [Known Limitations](#-known-limitations)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- **Add students**, **trainers**, and **courses**
- **Display** all students, trainers, or courses
- **Search** for a student or trainer by ID
- **Compare two students** (equality is based on student ID)
- **Calculate and display a trainer's salary** (hourly rate × working hours)
- **Assign a trainer to a course** by trainer ID
- Age validation (must be greater than 0)
- Menu-driven console interface with error handling for invalid input

---

## 🧩 OOP Concepts Demonstrated

| Concept | Where it appears |
|---------|------------------|
| **Abstraction** | `Person` is an abstract class with the abstract method `displayInfo()` |
| **Inheritance** | `Student` and `Trainer` extend `Person` |
| **Interface** | `Payable` declares `calculateSalary()`, implemented by `Trainer` |
| **Polymorphism** | `displayInfo()` is overridden in `Student` and `Trainer` |
| **Encapsulation** | All fields are private, with getters and setters |
| **Aggregation** | `Course` holds a reference to a `Trainer` |
| **Constructor overloading** | Default, parameterized, and **copy constructors** in `Student` |
| **Method overloading** | `TrainingCenter.addStudent(...)` accepts either a `Student` object or raw values |
| **Static members** | `Student.studentCount` tracks the number of created students |
| **Overriding `equals()` / `toString()`** | `Student` compares by ID; all entities have readable `toString()` output |

---

## 🗂 Class Diagram

```mermaid
classDiagram
    class Person {
        <<abstract>>
        -String id
        -String name
        -int age
        +displayInfo()* void
    }
    class Payable {
        <<interface>>
        +calculateSalary() double
    }
    class Student {
        -String courseName
        -static int studentCount
        +displayInfo() void
        +equals(Object) boolean
    }
    class Trainer {
        -String specialization
        -double hourlyRate
        -int workingHours
        +calculateSalary() double
        +displayInfo() void
    }
    class Course {
        -String courseId
        -String courseName
        -int duration
        -Trainer trainer
    }
    class TrainingCenter {
        -ArrayList~Student~ students
        -ArrayList~Trainer~ trainers
        -ArrayList~Course~ courses
    }

    Person <|-- Student
    Person <|-- Trainer
    Payable <|.. Trainer
    Course o-- Trainer
    TrainingCenter o-- Student
    TrainingCenter o-- Trainer
    TrainingCenter o-- Course
```

---

## 📂 Project Structure

```
.
└── main/
    ├── Main.java            # Entry point: console menu and input handling
    ├── TrainingCenter.java  # Core logic: add, display, search, compare
    ├── Person.java          # Abstract base class
    ├── Student.java         # Student entity
    ├── Trainer.java         # Trainer entity (implements Payable)
    ├── Course.java          # Course entity (aggregates a Trainer)
    └── Payable.java         # Interface for salary calculation
```

---

## 🚀 Getting Started

### Prerequisites

- **JDK 8** or later (check with `java -version`)

### Compile

```bash
javac -d out main/*.java
```

### Run

```bash
java -cp out main.Main
```

---

## 🖥 Usage

```
====================TRAINING CENTER MANAGEMENT SYSTEM====================
1. Add Student
2. Add Trainer
3. Add Course
4. Display Students
5. Display Trainers
6. Display Courses
7. Search Student
8. Search Trainer
9. Compare Two Students
10. Display Trainer Salary
11. Exit
Enter your choice:
```

### Example: adding a trainer

```
Enter your choice: 2
Enter ID: T01
Enter Name: Sara Ahmad
Enter Age: 32
Enter Specialization: Java
Enter HourlyRate: 25.5
Enter WorkingHours: 40
Trainer added successfully!
```

> Add a trainer **before** adding a course, since each course is linked to an existing trainer ID.

---

## 💰 Salary Calculation

```
Salary = hourlyRate × workingHours
```

For example, a rate of 25.5 and 40 working hours gives a salary of **1020.0**.

---

## ✅ Input Validation

- Age must be greater than 0 (re-prompts until valid)
- Non-numeric input in numeric fields is caught and the user is asked to try again
- Courses can only be created with an existing trainer ID
- Search and compare operations report clearly when an ID is not found

---

## ⚠️ Known Limitations

- Duplicate student or trainer IDs are not rejected.
- Hourly rate and working hours are not validated for negative values.
- A student's course is stored as free text and is not linked to a `Course` object.
- All data is stored in memory and is lost when the program exits.

---

## 🗺 Roadmap

- [ ] Persist data to files (CSV/JSON) or a database
- [ ] Prevent duplicate IDs
- [ ] Enroll students in actual `Course` objects
- [ ] Edit and delete records
- [ ] Unit tests with JUnit
- [ ] GUI version (JavaFX or Swing)

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">Made with ☕ and Java</p>
