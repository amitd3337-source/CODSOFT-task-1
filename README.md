
def calculator():
    print("Select Operation: +, -, *, /")
    operator = input("Enter operator: ")
    
    num1 = float(input("Enter first number: "))
    num2 = float(input("Enter second number: "))
    
    if operator == '+':
        result = num1 + num2
    elif operator == '-':
        result = num1 - num2
    elif operator == '*':
        result = num1 * num2
    elif operator == '/':
        # Error handling for division by zero
        if num2 == 0:
            return "Error! Division by zero."
        result = num1 / num2
    else:
        return "Invalid Operator"
    
    return f"Result: {result}"

print(calculator())
