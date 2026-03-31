# 🧠 Health Habit Tracker for Students (Python)

## 📌 Project Overview

The **Health Habit Tracker** is a lightweight, console-based Python application designed to promote self-awareness and consistency in daily health routines among students.

In a typical academic environment, students often experience irregular sleep cycles, inadequate hydration, minimal physical activity, and excessive screen exposure. This project aims to provide a **structured and data-driven approach** to monitor these habits in a simple and accessible manner.

While not intended as a medical or diagnostic tool, this tracker serves as a **behavioral awareness system**, encouraging users to reflect on and gradually improve their lifestyle choices.

---

## 🎯 Motivation

The idea for this project originates from real-life student experiences, including my own, where maintaining a balanced routine becomes difficult due to academic pressure and digital distractions.

Instead of building a complex application, the focus was to develop a **minimal yet functional system** that:

* Encourages daily habit logging
* Provides quick feedback through a computed health score
* Reinforces awareness through small advisory messages

This project also acts as a **practical implementation of core Python programming concepts**.

---

## 🗂️ Data Architecture & Storage

All user data is persistently stored in a structured CSV file named:

```
health_log.csv
```

### 📊 Schema Definition

The dataset follows a tabular structure with the following attributes:

* `date` → Record timestamp (YYYY-MM-DD format)
* `sleep_hours` → Total sleep duration in hours
* `water_glasses` → Number of glasses of water consumed
* `exercise_minutes` → Duration of physical activity
* `screen_hours` → Daily screen exposure
* `health_score` → Computed metric representing overall habit quality

### ⚙️ Data Handling Mechanism

* The file is **auto-generated** if it does not exist
* Data is appended using **file I/O operations in Python**
* CSV format ensures **interoperability with tools like Microsoft Excel, Google Sheets, and text editors**
* Basic validation and exception handling are implemented to ensure data integrity

---

## 🚀 Functional Workflow

### ▶️ Execution Steps

1. Install **Python 3.x** (recommended: Python 3.8 or above)
2. Clone or download the project directory
3. Open a terminal or command prompt in the project root
4. Execute the program:

```bash
python app.py
```

*(Use `python3 app.py` if required depending on your environment)*

---

### 📋 Menu-Driven Interface

Upon execution, the application launches a **CLI-based interactive menu**:

* **Option 1: Add Today’s Record**
  Prompts the user to input daily health parameters and stores them persistently

* **Option 2: Display Last 7 Records Summary**
  Retrieves and presents recent entries, enabling quick trend analysis

* **Option 3: Exit Application**
  Gracefully terminates the program

---

## 🧮 Health Score Computation

The application calculates a **custom health score** based on user inputs such as sleep, hydration, activity, and screen time.

* The scoring logic is **heuristic and user-defined**, not based on clinical standards
* A brief advisory message is generated alongside the score to provide **contextual feedback**

---

## 🛠️ Technical Implementation

This project demonstrates the application of several foundational Python concepts:

* **Modular Programming (Functions)**
* **Control Flow (Loops & Conditional Statements)**
* **Data Structures (Lists & Basic Collections)**
* **File Handling (CSV Read/Write Operations)**
* **Object-Oriented Programming (Class Design)**
* **Exception Handling (Robust Input Validation)**

The codebase is intentionally kept simple for **educational clarity and extensibility**.

---

## 📁 Project Structure

```
/project-root
│
├── app.py                # Main application logic
├── health_log.csv        # Auto-generated data file
├── screenshots/          # UI/output screenshots (optional)
├── recordings/           # Demo recordings (optional)
└── README.md             # Project documentation
```

---

## ⚠️ Disclaimer

* This project is **not a medical or healthcare tool**
* The health score is a **simplified representation** and should not be interpreted as a diagnostic measure
* It is intended solely for **learning and habit-awareness purposes**



## 📝 Additional Notes

* The logic and scoring system can be further enhanced or customized
* The project can be extended into a GUI or web-based system
* Future improvements may include data visualization, reminders, and analytics

