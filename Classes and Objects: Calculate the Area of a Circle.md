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

class cse:

 def mech(self, radius):
    
   return math.pi * (radius ** 2)


r = float(input("Enter the radius of the circle: "))

obj = cse()

area = obj.mech(r)

print(f"Area of the circle: {area:.2f}")


## Output

Enter the radius of the circle: 5

Area of the circle: 78.54


## Result
The program defined class cse with method mech(self, radius), computed $\pi \times 5^2 \approx 78.54$ for input radius 5, and printed the area of the circle.
