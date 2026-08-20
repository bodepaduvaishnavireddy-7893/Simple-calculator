# Simple-calculator
# Simple Calculator Program

print("----- SIMPLE CALCULATOR -----")

num1 = float(input("Enter first number: "))
operator = input("Enter operator (+, -, *, /): ")
num2 = float(input("Enter second number: "))

if operator == "+":
    result = num1 + num2
elif operator == "-":
    result = num1 - num2
elif operator == "*":
    result = num1 * num2
elif operator == "/":
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Cannot divide by zero"
else:
    result = "Invalid operator"

print("Result:", result)
OUTPUT:----- SIMPLE CALCULATOR -----
Enter first number: 25
Enter operator (+, -, *, /): *
Enter second number: 4
Result: 100.0
