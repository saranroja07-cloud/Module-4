# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

import math

class Cse:

    def mech(self,a):
    
        area=math.pi*a*a
        print(f"Area of circle: {area:.2f}")
        
a=int(input())

obj=Cse()

obj.mech(a)

## Output
<img width="787" height="198" alt="Screenshot 2026-12-16 105922" src="https://github.com/user-attachments/assets/9dac46b4-5824-4f79-bc20-4ce048e6bfa2" />


## Result
Thus, the Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation is verified and executed successfully.
<img width="761" height="135" alt="image" src="https://github.com/user-attachments/assets/50796d1f-5169-48be-b6d8-e3ceac5e04ab" />## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
dict1 = {'a': 1, 'b': 2, 'c': 3}

dict2 = {'b': 20, 'c': 30, 'd': 40}

def merge(d1, d2):
    return {**d1, **d2}  
    
merged_dict = merge(dict1, dict2)

print("Merged dictionary:", merged_dict)


## Output
<img width="761" height="135" alt="Screenshot 2026-12-16 110017" src="https://github.com/user-attachments/assets/ce843375-4139-45af-b06d-5ab288048462" />


## Result
Thus, the Python program that merges **two dictionaries** and combines their key-value pairs is verified and successfully executed.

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
data = {'banana': 3, 'apple': 5, 'cherry': 2, 'date': 4}

sorted_by_keys = dict(sorted(data.items()))

sorted_by_values = dict(sorted(data.items(), key=lambda item: item[1]))

print("Original dictionary:", data)

print("Sorted by keys:", sorted_by_keys)

print("Sorted by values:", sorted_by_values)


## Sample Output
<img width="845" height="165" alt="Screenshot 2026-12-16 110301" src="https://github.com/user-attachments/assets/cc62a0fb-9169-4a61-807c-ff47f9bf012f" />


## Result
Thus, the To write a Python program that sorts a dictionary's: Keys in alphabetical order Values in alphabetical order is verified.

# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
list1=[5, 10, 20]

try: print(lst[5])

except: print("You're out of list range")


## Output
<img width="752" height="172" alt="Screenshot 2026-12-16 110420" src="https://github.com/user-attachments/assets/e6527bf8-3add-4315-94f5-08a49f487724" />


## Result
Thus, the Python program that handles an **IndexError** when trying to access an element beyond the available range of a list is verified.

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
f=open("story.txt","r") count=0 for lines in f:

   if lines[0] not in "T":
       count+=1 print(count)


## Output
<img width="296" height="115" alt="Screenshot 2026-12-16 110554" src="https://github.com/user-attachments/assets/01bdb97f-8055-42d2-91b9-51902c2b50c3" />


## Result
Thus, the Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'` is verified and executed successfully.

