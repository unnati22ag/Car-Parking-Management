# Car-Parking-Management
This is the repo of Car parking Management .
# 🚗 CP-15 Car Parking Management System

## 📖 Project Overview

The **CP-15 Car Parking Management System** is a simple console-based application developed using the **C Programming Language**. This project helps in managing a small parking area by automatically allocating parking slots, storing vehicle entry time, calculating parking charges, releasing occupied slots, and displaying the current parking status.

The project is designed for beginners who are learning C Programming concepts such as **Arrays, Loops, Functions, Switch Case, Conditional Statements, Variables, Constants, and Input Validation**.

Instead of maintaining parking records manually, this system performs all parking operations automatically. It reduces human effort, saves time, and calculates parking fees accurately.

This project is developed as a **Mini Project for C Programming Fundamentals** and demonstrates how basic programming concepts can be used to solve a real-world problem.

---

# 🎯 Problem Statement

Many small parking areas such as shopping malls, hospitals, schools, apartments, and office buildings still maintain parking records manually. In a manual system, the parking operator has to remember which parking slots are available, write vehicle details on paper, calculate parking charges manually, and update parking records after every vehicle leaves.

This process takes more time and increases the chances of mistakes. During busy hours, it becomes difficult to manage all vehicles properly. Wrong parking charges, incorrect slot allocation, and confusion about available parking spaces are common problems.

To solve these problems, a simple software system is required that can automatically manage parking slots and calculate parking charges without manual calculations.

---

# 💡 Proposed Solution

The proposed solution is a **Console-Based Car Parking Management System** developed using the C Programming Language.

The system automatically performs the following tasks:

- Allocates the first available parking slot.
- Stores the vehicle entry time.
- Calculates parking duration.
- Calculates parking charges automatically.
- Releases the parking slot after payment.
- Displays the current parking status.
- Validates incorrect user inputs.
- Continues running until the user exits the application.

This automation makes the parking management process faster, easier, and more accurate.

---

# 🎯 Project Objectives

The main objectives of this project are:

- To develop a simple parking management system using C Programming.
- To automate the parking slot allocation process.
- To store the entry time of every parked vehicle.
- To calculate parking charges automatically.
- To display occupied and empty parking slots.
- To reduce manual work in parking management.
- To provide a simple menu-driven interface.
- To improve programming skills using real-world applications.
- To understand the practical use of arrays and loops.
- To implement functions for modular programming.

---

# ✨ Features

The system provides the following features:

✅ Allocate a parking slot automatically.

✅ Store the vehicle entry time.

✅ Display the parking status.

✅ Vacate a parking slot.

✅ Calculate parking charges automatically.

✅ Handle overnight parking.

✅ Validate invalid slot numbers.

✅ Validate invalid time inputs.

✅ Menu-driven user interface.

✅ Fast and easy parking management.

---

# 👥 Target Users

This project can be used by:

- Shopping Malls
- Apartment Parking Areas
- Hospitals
- Schools and Colleges
- Office Buildings
- Restaurants
- Small Parking Lots
- Security Guards
- Parking Operators

---

# 🛠 Technologies Used

Programming Language:
- C Programming

Development Environment:
- Visual Studio Code

Compiler:
- GCC Compiler (MinGW)

Operating System:
- Windows

Version Control:
- Git

Repository Hosting:
- GitHub

---

# 📚 C Programming Concepts Used

This project uses the following C Programming concepts:

### Arrays

Arrays are used to store the parking slot status and entry time of each parked vehicle.

### Functions

Different functions are created to perform different tasks such as allocating a parking slot, releasing a parking slot, displaying parking status, and controlling the menu.

### Loops

The project uses **for loops** to search parking slots and display parking status. A **while loop** is used to continuously display the menu until the user chooses to exit.

### Switch Case

The switch statement is used to perform different operations based on the user's menu selection.

### Conditional Statements

The project uses if and else statements to validate user input, check parking availability, calculate parking charges, and handle overnight parking.

### Variables

Variables are used to store user input, parking duration, parking charges, slot numbers, and menu choices.

### Constants

The project uses constants to define the total number of parking slots, the base parking rate, and the hourly parking rate.

---

# ⚙ How the System Works

The working of the system is very simple.

### Step 1

The program starts and displays the main menu.

### Step 2

The user selects an option from the menu.

### Step 3

If the user selects **Allocate Parking Slot**, the program asks for the entry hour.

### Step 4

The program searches for the first available parking slot.

### Step 5

If an empty slot is available, it is allocated to the vehicle and the entry time is stored.

### Step 6

If the user selects **Vacate Parking Slot**, the program asks for the slot number and exit time.

### Step 7

The parking duration is calculated.

### Step 8

The parking fee is calculated automatically.

### Step 9

The parking slot becomes available again.

### Step 10

If the user selects **Display Parking Status**, the program displays all parking slots as either **EMPTY** or **OCCUPIED**.

### Step 11

The program keeps running until the user selects **Exit**.

---

# 🚘 Parking Charge Calculation

The parking charges are calculated using the following rules:

- The first hour costs **$5.00**.
- Every additional hour costs **$2.00**.
- If the parking duration is less than one hour, the minimum charge is one hour.
- Overnight parking is also handled correctly by the program.

Example:

Parking Time = 5 Hours

First Hour = $5

Remaining 4 Hours = 4 × $2 = $8

Total Parking Charge = $13

---

# 📂 Project Structure

```
CP-15-Car-Parking-Management-System
│
├── main.c
├── README.md
├── Output Screenshots
└── LICENSE (Optional)
```

---

# ▶ How to Run the Project

Step 1

Download or clone this repository.

Step 2

Open the project in Visual Studio Code.

Step 3

Compile the program using GCC Compiler.

```
gcc main.c -o parking
```

Step 4

Run the program.

```
parking
```

or

```
./parking
```

depending on your operating system.

---

# 📌 Advantages

- Easy to understand.
- Beginner-friendly project.
- Simple menu-driven interface.
- Automatic parking slot allocation.
- Automatic parking fee calculation.
- Reduces manual work.
- Saves time.
- Improves accuracy.
- Easy to maintain.
- Suitable for C Programming learners.

---

# ⚠ Limitations

- Maximum parking slots are fixed.
- Vehicle number is not stored.
- Customer name is not stored.
- Data is not saved after closing the program.
- No file handling is used.
- No database is connected.
- Only console-based interface is available.

---

# 🚀 Future Enhancements

The project can be improved in the future by adding:

- File Handling
- Vehicle Number Storage
- Customer Details
- Date and Time Management
- Password Protection
- Admin Login
- Dynamic Parking Slots
- Graphical User Interface (GUI)
- Database Connectivity
- Online Parking Reservation

---

# 📖 Learning Outcomes

After completing this project, I learned:

- How to use arrays in real-world applications.
- How functions make programs modular.
- How loops are used for searching and displaying data.
- How switch case controls menu-driven programs.
- How conditional statements help in decision making.
- How to calculate parking charges automatically.
- How to solve real-world problems using C Programming.
- How to organize a complete programming project.
- How to use Git and GitHub for project management.

---

# 🎓 Conclusion

The CP-15 Car Parking Management System is a simple and useful C Programming mini project that demonstrates the practical use of programming concepts in solving real-world problems. The system automates parking slot allocation, parking charge calculation, and parking management through an easy-to-use console interface.

This project improves programming knowledge and provides hands-on experience in implementing arrays, loops, functions, switch statements, and conditional logic. It serves as a strong foundation for developing more advanced parking management systems in the future.

---

# 👩‍💻 Author

**Name:** Unnati Agrawal

**Course:** B.Tech CSE (AI & ML)

**Project:** CP-15 Car Parking Management System

**Programming Language:** C

