# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
my_tuple = (1, 2, 3, 'a', 'n', 5, 8, 10)

print("Tuple:", my_tuple)

if 'n' in my_tuple:
    print("'n' exists in the tuple")
else:
    print("'n' does not exist in the tuple")

if 8 in my_tuple:
    print("8 exists in the tuple")
else:
    print("8 does not exist in the tuple")
```

## Output
```
Tuple: (1, 2, 3, 'a', 'n', 5, 8, 10)
'n' exists in the tuple
8 exists in the tuple
```
## Result
Thus, the Python program to check whether the elements 'n' and 8 exist in a tuple was successfully executed, and the output was verified.
