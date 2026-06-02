[README.md](https://github.com/user-attachments/files/28494801/README.md)# Bus-Management-System
Its my first repository which includes a console based School or College bus management system built with help of C programming language-featuring file handling, input validation, and CRUD operations.
[Uploading README.md…]<div align="center">

# 🚌 School Bus Management System

### A Console-Based Application Built in C Programming Language

![Language](https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey?style=for-the-badge)
![Compiler](https://img.shields.io/badge/Compiler-GCC%20%7C%20TurboC-green?style=for-the-badge)
![Storage](https://img.shields.io/badge/Storage-File%20Based-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> *A lightweight, file-based bus record management system that eliminates paperwork for schools — built entirely with core C programming concepts.*

</div>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack & Concepts Used](#-tech-stack--concepts-used)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [System Demo](#-system-demo)
- [Data Structure](#-data-structure)
- [File Storage Format](#-file-storage-format)
- [Test Cases](#-test-cases)
- [Future Scope](#-future-scope)
- [Authors](#-authors)

---

## 🎯 About the Project

Managing school buses manually using registers and paper records is slow, error-prone, and inefficient. This project solves that problem with a simple yet effective **console-based School Bus Management System** built in **C Programming Language**.

It was developed as a **Project Based Learning (PBL)** submission under the guidance of **Mr. Rajendra Singh Bisht**, Assistant Professor, Department of CSE, **Graphic Era Hill University, Bhimtal Campus**.

The system allows a school admin to:
- Maintain complete bus records digitally
- Search for any bus in seconds
- Delete outdated records cleanly
- Ensure data persists across sessions using file handling

---

## ✨ Features

| Feature | Description |
|---|---|
| ➕ **Add Bus Record** | Store Bus ID, Driver Name, Route, Seating Capacity & Student Count |
| 📋 **Display All Records** | View all buses in a clean formatted table |
| 🔍 **Search by Bus ID** | Instantly find any bus record by its unique ID |
| 🗑️ **Delete Record** | Safely remove a bus record without affecting others |
| ✅ **Input Validation** | Driver name and route accept alphabets only — no numbers or symbols |
| 💾 **Persistent Storage** | Data saved in `bus_records.txt` — survives program restarts |
| 🛡️ **Error Handling** | Handles missing files, wrong inputs, and invalid menu choices |
| 🔁 **Buffer Management** | `cleanInput()` prevents input-skipping bugs after numeric `scanf()` |

---

## 🛠️ Tech Stack & Concepts Used

```
Language  →  C Programming
Compiler  →  GCC (MinGW for Windows) / Turbo C
IDE       →  Code::Blocks / Dev-C++ / VS Code
Storage   →  Plain Text File (bus_records.txt)
```

**Core C Concepts Applied:**

| Concept | Usage in Project |
|---|---|
| `struct` / `typedef` | `Bus` structure to hold all bus data fields |
| File Handling | `fopen()`, `fclose()`, `fprintf()`, `fscanf()`, `remove()`, `rename()` |
| String Functions | `fgets()`, `strcspn()`, `strlen()` from `string.h` |
| Character Validation | `isalpha()` from `ctype.h` for name/route validation |
| Control Flow | `while(1)` loop, `switch-case`, `do-while` retry loops |
| Functions | Separate modular functions for each operation |
| Input Buffer | `getchar()` loop in `cleanInput()` to flush input buffer |

---

## 📁 Project Structure

```
bus-management-system/
│
├── bus_management.c      ← Main source code (all modules)
├── bus_records.txt       ← Auto-created on first run (data file)
├── temp.txt              ← Temporary file used during delete (auto-managed)
└── README.md             ← You are here!
```

---

## ▶️ How to Run

### On Windows (Using GCC / MinGW)

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/bus-management-system.git

# Step 2: Navigate into the folder
cd bus-management-system

# Step 3: Compile the program
gcc bus_management.c -o bus_management

# Step 4: Run the program
./bus_management
```

### On Linux / Ubuntu

```bash
gcc bus_management.c -o bus_management
./bus_management
```

### On Turbo C (Windows)

1. Open Turbo C IDE
2. Open `bus_management.c`
3. Press `Alt + F9` to Compile
4. Press `Ctrl + F9` to Run

> ⚠️ **Note:** `bus_records.txt` is created automatically when you add the first record. No manual setup required.

---

## 🖥️ System Demo

```
=== SCHOOL BUS MANAGEMENT SYSTEM ===
1. Add New Bus Record
2. Display All Bus Records
3. Search Bus by ID
4. Delete Bus Record
5. Exit
Enter your choice (1-5): 2

=== CURRENT BUS RECORDS ===
Bus ID     Driver Name          Route                     Capacity        Students No.
--------------------------------------------------------------------------------------------
1          Ram Singh            Bhimtal                   40              35
2          Mohan Lal            Nainital                  50              48
3          Suresh Kumar         Haldwani                  45              30
```

---

## 🗂️ Data Structure

```c
typedef struct {
    int  id;                // Unique Bus ID
    char driver_name[50];   // Driver's full name (alphabets only)
    char route[100];        // Route / destination name (alphabets only)
    int  capacity;          // Total seating capacity of the bus
    int  student_count;     // Number of students currently assigned
} Bus;
```

---

## 💾 File Storage Format

Each bus record is stored across **5 lines** in `bus_records.txt`:

```
1
Ram Singh
Bhimtal
40
35
2
Mohan Lal
Nainital
50
48
```

> This structured format allows `fscanf()` with `%[^\n]` to correctly read string fields containing spaces.

---

## 🧪 Test Cases

| # | Test Case | Input | Expected Output | Result |
|---|---|---|---|---|
| TC-01 | Add valid bus record | ID:1, Ram Singh, Bhimtal, 40, 35 | Record added successfully | ✅ Pass |
| TC-02 | Number in driver name | Driver: Ram123 | Invalid Name! Reprompt shown | ✅ Pass |
| TC-03 | Symbol in route | Route: Bhimtal@1 | Invalid Route! Reprompt shown | ✅ Pass |
| TC-04 | Display all records | Option 2 | Formatted table with all records | ✅ Pass |
| TC-05 | Display with no file | Option 2 (no records) | No records found message | ✅ Pass |
| TC-06 | Search existing ID | Search ID: 1 | Full bus details displayed | ✅ Pass |
| TC-07 | Search non-existing ID | Search ID: 99 | Bus ID 99 not found | ✅ Pass |
| TC-08 | Delete existing record | Delete ID: 1 | Deleted successfully | ✅ Pass |
| TC-09 | Delete non-existing ID | Delete ID: 50 | Bus ID 50 not found | ✅ Pass |
| TC-10 | Invalid menu choice | Enter: 9 | Invalid choice message | ✅ Pass |

**All 10 test cases passed ✅**

---

## 🔭 Future Scope

- [ ] **Edit/Update Feature** — Modify existing bus records without deleting them
- [ ] **Binary File Storage** — Faster access and better security than plain text
- [ ] **Admin Login System** — Restrict access to authorised users only
- [ ] **Report Generation** — Total buses, total students, average bus occupancy
- [ ] **Alphanumeric Route Names** — Support routes like NH44, Sector-15
- [ ] **GUI Version** — Rebuild using C++ with Qt framework or Python with Tkinter

---

## 👩‍💻 Authors

| Name | Roll No. | Section |
|---|---|---|
| **Jasmin Kaur** | B.Tech CSE | B |
| **Ayushi** | B.Tech CSE | B |
| **Ayush Mahara** | B.Tech CSE | B |

**Under the Guidance of:**
**Mr. Rajendra Singh Bisht** — Assistant Professor, Dept. of CSE
Graphic Era Hill University, Bhimtal Campus

---

## 📚 References

- Yashavant Kanetkar — *Let Us C*, 17th Edition, BPB Publications
- Brian W. Kernighan & Dennis M. Ritchie — *The C Programming Language*, 2nd Edition
- [GeeksforGeeks — File Handling in C](https://www.geeksforgeeks.org/file-handling-c/)
- [TutorialsPoint — C Programming](https://www.tutorialspoint.com/cprogramming/)
- [cppreference.com — C Standard Library](https://en.cppreference.com/w/c)

---

<div align="center">

⭐ **If this project helped you, give it a star!** ⭐

*Made with ❤️ using C Programming | Graphic Era Hill University*

</div>
()
