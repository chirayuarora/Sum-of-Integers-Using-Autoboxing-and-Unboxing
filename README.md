# Sum of Integers Using Autoboxing and Unboxing

## 📘 Objective
A simple Java program demonstrating **autoboxing**, **unboxing**, and **string parsing** to calculate the sum and average of integers provided as string inputs.

---

## ⚙️ Features
- Accepts integer inputs as strings.
- Uses `Integer.parseInt()` for parsing.
- Stores values in `ArrayList<Integer>`.
- Demonstrates:
  - Autoboxing (`int` → `Integer`)
  - Unboxing (`Integer` → `int`)
  - Explicit boxing/unboxing using `valueOf()` and `intValue()`.
- Handles invalid input gracefully.

---

## 🧠 Concepts Covered
- **Autoboxing:** Automatic conversion from primitive `int` to `Integer`.
- **Unboxing:** Automatic conversion from `Integer` to primitive `int`.
- **String Parsing:** Using `Integer.parseInt()` to convert user input to integers.

---

## 🧩 Example
=== Sum Calculator with Autoboxing ===
How many numbers do you want to enter? 3
Enter 3 integers (one per line):
Number 1: 10
Number 2: 20
Number 3: 30

=== Calculating Sum ===
Adding 10 (unboxed), running total: 10
Adding 20 (unboxed), running total: 30
Adding 30 (unboxed), running total: 60

=== Results ===
Numbers entered: [10, 20, 30]
Total count: 3
Sum of all numbers: 60
Average: 20.00


## 🖥️ How to Run
1. Save the file as `A_SumWithAutoboxing.java`.
2. Compile the program:
   ```bash
   javac A_SumWithAutoboxing.java

Run it:
java A_SumWithAutoboxing

📄 Author
Chirayu Arora

🏷️ Tags
Java Autoboxing Unboxing Integer ArrayList Parsing Fundamentals