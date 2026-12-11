# 🎓 Training Center Management System

A console application written in Java to manage students, trainers and courses in a training center. It was built to practice Object-Oriented Programming (OOP).

## ✨ Features
- Add and display students, trainers and courses
- Search for a student or trainer by ID
- Assign a trainer to a course
- Compare two students by ID
- Calculate a trainer’s salary (hourly rate × working hours)
- Reject ages of zero or below, and handle non-numeric input

## 🧠 OOP Concepts
| Concept | Where it is used |
|---|---|
| Abstraction | Abstract class `Person` |
| Inheritance | `Student` and `Trainer` extend `Person` |
| Interface | `Trainer` implements `Payable` |
| Encapsulation | Private fields with getters and setters |
| Polymorphism | Overridden `displayInfo()` and `toString()` |
| Overloading | `addStudent()` and constructors |
| Aggregation | `Course` holds a `Trainer` |
| Static members | Student counter in `Student` |

## 📁 Project Structure
| File | Role |
|---|---|
| `Main.java` | Menu and user input |
| `TrainingCenter.java` | Management logic |
| `Person.java` | Base class |
| `Student.java` | Student data |
| `Trainer.java` | Trainer data and salary |
| `Course.java` | Course data |
| `Payable.java` | Salary interface |

## 🚀 Getting Started
**Requirement:** JDK 8 or later.

```bash
git clone https://github.com/DuniaAlleddawi/training-center-management.git
cd training-center-management
javac -d out *.java
java -cp out main.Main
```

## 🖥️ Menu
```text
1. Add Student            7. Search Student
2. Add Trainer            8. Search Trainer
3. Add Course             9. Compare Two Students
4. Display Students      10. Display Trainer Salary
5. Display Trainers      11. Exit
6. Display Courses
```

> Add a trainer before adding a course, because each course needs a trainer ID.

## 🔮 Future Improvements
- Save data to files or a database
- Prevent duplicate IDs
- Validate hourly rate, working hours and duration

## 👩‍💻 Author
**Dunia Alleddawi**
[GitHub](https://github.com/DuniaAlleddawi) · [LinkedIn](https://www.linkedin.com/in/duniaalleddawi)
