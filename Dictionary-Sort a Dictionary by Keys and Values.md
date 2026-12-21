# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
dictionary = {'c': 'apple', 'a': 'mango', 'b': 'banana'}

by_keys = dict(sorted(dictionary.items()))
by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original:", dictionary)
print("Sorted by keys:", by_keys)
print("Sorted by values:", by_values)
```

## Sample Output
<img width="1680" height="322" alt="image" src="https://github.com/user-attachments/assets/aeeb9481-fd32-4b91-9861-f75adac8d354" />


## Result
Thus, the Python program to sort a dictionary by its keys and by its values in alphabetical order was written and executed successfully, and the output was verified.

