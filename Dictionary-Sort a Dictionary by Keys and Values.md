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
d = {'c': 30, 'a': 10, 'b': 20}

print("Original:", d)

a = dict(sorted(d.items()))
print("Sorted by keys:", a)

b = dict(sorted(d.items(), key=lambda item: item[1]))
print("Sorted by values:", b)

## Sample Output
<img width="610" height="81" alt="image" src="https://github.com/user-attachments/assets/801d3e7a-7c70-49ac-9dbd-08f66024284e" />


## Result
Thus a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order


