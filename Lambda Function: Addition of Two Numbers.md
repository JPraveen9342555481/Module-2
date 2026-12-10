# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```python
rows = int(input("Enter the number of rows: "))

for n in range(rows):
    print(" " * (rows - n - 1), end="")
    value = 1

    for k in range(n + 1):
        print(value, end=" ")
        value = value * (n - k) // (k + 1)

    print()
```

## Output
```
Enter the number of rows: 5
    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1
```
## Result
The program generated Pascal’s Triangle for the requested number of rows.
Successfully Completed! 
