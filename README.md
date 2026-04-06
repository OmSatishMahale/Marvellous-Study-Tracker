# Marvellous Study Tracker App (Java)

## Project Overview

The **Marvellous Study Tracker App** is a **console-based Java application** designed to help students **log, track, summarize, and export** their daily study activities.

It enables users to maintain structured study records, view insights grouped by **date or subject**, and export logs into a **CSV file** for offline tracking.

This project demonstrates practical usage of:

* **Java Collections (ArrayList, TreeMap)**
* **File I/O operations**
* **Object-Oriented Programming (OOP)** 

---

## Key Features

### Insert Study Log

* Record study sessions with:

  * Auto-generated **date**
  * **Subject**
  * **Duration (hours)**
  * **Description**

---

### Display Logs

* View all stored study logs in memory

---

### Summary by Date

* Displays total study hours grouped by **date**

---

### Summary by Subject

* Displays total study hours grouped by **subject**

---

### Export to CSV

* Export all logs into:

  * `MarvellousStudy.csv`
* Enables offline tracking and analysis

---

### User-Friendly Console Menu

* Menu-driven interface using **switch-case**
* Easy navigation for all operations

---

## Technologies Used

### Language

* Java

### Packages & APIs

* `java.util.*` → ArrayList, TreeMap, Scanner
* `java.time.LocalDate` → Auto-generates date
* `java.io.*` → File handling & CSV export 

---

## Project Flow

1. Launch application → Menu displayed
2. Insert new study log (date auto-generated)
3. Display all logs
4. View summary by date
5. View summary by subject
6. Export logs to CSV
7. Exit application 

---

## Classes & Responsibilities

### StudyLog

* Represents a single study session
* **Attributes:**

  * `LocalDate date`
  * `String subject`
  * `double duration`
  * `String description`
* **Methods:**

  * Constructor
  * Getters
  * `toString()`

---

### StudyTracker

* Manages all study logs
* **Attributes:**

  * `ArrayList<StudyLog> database`
* **Methods:**

  * `InsertLog()`
  * `DisplayLog()`
  * `SummaryByDate()`
  * `SummaryBySubject()`
  * `ExportCSV()`

---

### StudyTrackerApp (Main Class)

* Contains `main()` method
* Handles:

  * Menu-driven interface
  * User input
  * Method calls to StudyTracker 

---

## How to Run

### Compile the Program

```bash id="8r3txy"
javac StudyTrackerApp.java
```

### 2️⃣ Run the Application

```bash id="q7n2fk"
java StudyTrackerApp
```

---

## 💻 Example Usage (Console Flow)

```text id="v5d9kx"
====== Marvellous Study Tracker ======
1. Insert Study Log
2. Display All Logs
3. Summary By Date
4. Summary By Subject
5. Export to CSV
6. Exit

Enter choice: 1

Enter Subject: Java Programming
Enter Duration (hours): 2.5
Enter Description: Practiced ArrayList and TreeMap

Study log added successfully for date: 2025-09-13
```

---

## Sample CSV Output

```csv id="3n8xyt"
Date,Subject,Duration,Description
2025-09-13,Java Programming,2.5,Practiced ArrayList and TreeMap
2025-09-13,Database,1.5,Revised SQL Joins
```

---

## Project Objective

The goal of this project is to build a **utility-driven application** that helps users track study habits while demonstrating:

* Data management using collections
* File handling using CSV
* Clean OOP-based design

---

## Learning Outcomes

* Strong understanding of **Java OOP concepts**
* Practical use of **Collections Framework**
* Experience with **File Handling (CSV export)**
* Ability to build **menu-driven console applications**
* Hands-on with **real-world utility application design** 

---
