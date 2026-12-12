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
~~~
import math

class cse:
    def mech(self, r):
        area = math.pi * (r ** 2)
        print(f"Area of the circle: {area:.2f}")

r = float(input("Enter the radius of the circle: "))
obj = cse()
obj.mech(r)
~~~
## Output

<img width="700" height="117" alt="image" src="https://github.com/user-attachments/assets/d58c4df7-d5bb-484d-8833-f03859d36577" />


## Result
Thus, the Python program to calculate the area of a circle using the cse class and mech method has been written and executed successfully, and the output was verified.
