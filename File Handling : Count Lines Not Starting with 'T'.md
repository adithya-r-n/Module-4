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

```
# Open story.txt in read mode
file = open("story.txt", "r")
count = 0

# Iterate through each line of the file
for line in file:
    if line[0] != 'T':
        count += 1

file.close()

# Print the total count of lines not starting with 'T'
print("Number of lines not starting with 'T':", count)
```
## Output
```
The boy is playing there.
A playground is near the house.
The ground is very big.
India is my country.
An aeroplane is flying in the sky.
```
## Result
Thus, the Python program to count the number of lines in story.txt that do not start with the alphabet 'T' has been executed successfully, and the output was verified.
