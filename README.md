# Hollow Pyramid Star Pattern in Python

## 📌 Overview

This Python program prints a **Hollow Pyramid Star Pattern** using nested `for` loops.

The program uses spaces and asterisks (`*`) to create a pyramid shape with an empty interior. The last row is completely filled with stars.

## 🛠️ Concepts Used

- Python `for` loop
- Nested `for` loops
- `range()` function
- Conditional statements (`if`)
- String multiplication
- `print()` function with `end` parameter

## 💻 Source Code

```python
n = 4

for i in range(1, n+1):
    print(" " * (n - i), end=" ")

    for j in range(1, 2*i):
        if j == 1 or j == 2*i - 1 or i == n:
            print("*", end=" ")
        else:
            print(" ", end=" ")

print()
```

## ▶️ Output

```text
    *
   * *
  *   *
 * * * * *
```

## ⚙️ How It Works

1. **Initialize the number of rows**
   - `n = 4` defines the height of the pyramid.

2. **Outer loop**
   - `for i in range(1, n+1)` controls the number of rows.

3. **Print leading spaces**
   - `" " * (n - i)` prints spaces before the stars to align the pyramid.

4. **Inner loop**
   - `for j in range(1, 2*i)` controls the number of positions in each row.

5. **Apply conditions**
   - `j == 1`: Prints the first star.
   - `j == 2*i - 1`: Prints the last star.
   - `i == n`: Prints stars across the entire last row.
   - Otherwise, prints spaces to keep the pyramid hollow.

6. **Print the pattern**
   - `end=" "` keeps the output on the same line.
   - `print()` moves to a new line after the loops finish.

## 📚 Key Learning Outcomes

- Understanding nested loops.
- Creating patterns using Python.
- Using conditions inside loops.
- Controlling spaces and alignment.
- Understanding the `end` parameter in `print()`.

## 👨‍💻 Author

Pranay Jadhao
