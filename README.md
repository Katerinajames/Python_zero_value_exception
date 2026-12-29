---

# division.py

A Python program that divides two numbers and handles errors with `try / except`.

### How It Works

The program asks for two numbers and prints `x / y`. If `y` is 0, it catches `ZeroDivisionError`. If the input is not a number, `int(...)` raises `ValueError` and that is caught too. A `while True` loop asks again after an error, and `break` exits only when the division succeeds.

### Features

- `try / except` with two exception types
- `ZeroDivisionError` and `ValueError` handling
- Retry loop with `while True` and `break`

### How to Run

```bash
python division.py
```

### Example

```
Enter the first number: 10
Enter the second number: 0
The second number can't be zero!
Enter the first number: 10
Enter the second number: 2
5.0
```
