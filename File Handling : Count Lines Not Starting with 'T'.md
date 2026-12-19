# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
# Create the file
f = open("story.txt", "w")
f.write("The sun is bright.\n")
f.write("Hello everyone.\n")
f.write("This is Python.\n")
f.write("Welcome to class.\n")
f.close()

# Read the file
count = 0

f = open("story.txt", "r")

for line in f:
    if not line.startswith('T'):
        count += 1

f.close()

print("Count:", count)

## Output
<img width="785" height="81" alt="image" src="https://github.com/user-attachments/assets/b3d015b6-8e9b-458f-9401-42ba4939221f" />


## Result
thus, a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

