Welcome to the CAlc wiki!
# Simple calculator program in Python

# Addition function
def add(num1, num2):
    return num1 + num2

# Subtraction function
def subtract(num1, num2):
    return num1 - num2

# Multiplication function
def multiply(num1, num2):
    return num1 * num2

# Division function
def divide(num1, num2):
    return num1 / num2

# Getting input from user
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

# Performing calculations and printing result
print("Addition:", add(num1, num2))
print("Subtraction:", subtract(num1, num2))
print("Multiplication:", multiply(num1, num2))
print("Division:", divide(num1, num2))