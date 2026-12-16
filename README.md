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
