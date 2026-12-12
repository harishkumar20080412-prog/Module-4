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
~~~
count = 0

with open("story.txt", "r") as file:
    for line in file:
        if line[0] != 'T':
            count += 1

print("Number of lines not starting with 'T':", count)
~~~
## Output

<img width="600" height="121" alt="image" src="https://github.com/user-attachments/assets/a09b9402-ed20-4ed1-8d12-d6a5b7503c08" />

<img width="608" height="66" alt="image" src="https://github.com/user-attachments/assets/d8c03a23-ada9-4de3-8bd8-fa2d3efb9dce" />

## Result
Thus, the Python program to count the number of lines in story.txt that do not start with 'T' has been written and executed successfully, and the output was verified.
