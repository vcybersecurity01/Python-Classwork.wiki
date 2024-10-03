Welcome to the Python-Classwork wiki!
Python Basic Programming Exercises
Q1: What is the output of following expression
    5 + 4 * 9 % (3 + 1) / 6 - 1
result = 5 + 4 * 9 % (3 + 1) / 6 - 1
print(result)
4.0
Q2: Write a program to check if a Number is Odd or Even. Take number as a input from user at runtime.
number = int(input("Enter a number: "))
​
if number % 2 == 0:
    print(f"{number} is Even.")
else:
    print(f"{number} is Odd.")
Enter a number: 3
3 is Odd.
Q3: Write a program to display the multiplication table by taking a number as input. 
    [Hint : Use print statement inside of a loop]
# Get user input
number = int(input("Enter a number to display its multiplication table: "))
​
# Display multiplication table
for i in range(1, 11):  # Loop from 1 to 10
    print(f"{number} x {i} = {number * i}")
Enter a number to display its multiplication table: 2
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
2 x 4 = 8
2 x 5 = 10
2 x 6 = 12
2 x 7 = 14
2 x 8 = 16
2 x 9 = 18
2 x 10 = 20
Q4: Write a program which will find all numbers between 2000 and 3200 which are divisible by 7 
    but are not a multiple of 5.
 
Note: The numbers obtained should be printed in a comma-separated sequence on a single line.
# Find numbers between 2000 and 3200 that are divisible by 7 but not multiples of 5
result = [str(num) for num in range(2000, 3201) if num % 7 == 0 and num % 5 != 0]
​
# Join the list into a single string with commas and print it
print(",".join(result))
​
2002,2009,2016,2023,2037,2044,2051,2058,2072,2079,2086,2093,2107,2114,2121,2128,2142,2149,2156,2163,2177,2184,2191,2198,2212,2219,2226,2233,2247,2254,2261,2268,2282,2289,2296,2303,2317,2324,2331,2338,2352,2359,2366,2373,2387,2394,2401,2408,2422,2429,2436,2443,2457,2464,2471,2478,2492,2499,2506,2513,2527,2534,2541,2548,2562,2569,2576,2583,2597,2604,2611,2618,2632,2639,2646,2653,2667,2674,2681,2688,2702,2709,2716,2723,2737,2744,2751,2758,2772,2779,2786,2793,2807,2814,2821,2828,2842,2849,2856,2863,2877,2884,2891,2898,2912,2919,2926,2933,2947,2954,2961,2968,2982,2989,2996,3003,3017,3024,3031,3038,3052,3059,3066,3073,3087,3094,3101,3108,3122,3129,3136,3143,3157,3164,3171,3178,3192,3199
Q5: Count the elements of each datatype inside the list and display in output
    [2, 3, 'Py', '10', 1, 'SQL', 5.5, True, 3, 'John', None, 7]    
from collections import Counter
​
# Define the list
data_list = [2, 3, 'Py', '10', 1, 'SQL', 5.5, True, 3, 'John', None, 7]
​
# Create a Counter to count datatypes
datatype_counter = Counter(type(item) for item in data_list)
​
# Display the counts
for datatype, count in datatype_counter.items():
    print(f"{datatype.__name__}: {count}")
​
int: 5
str: 4
float: 1
bool: 1
NoneType: 1
Q6: Add all values from the list with numeric datatypes 
    [2, 3, 'Py', '10', 1, 'SQL', 5.5, True, 3, 'John', None, 7] 
# Define the list
data_list = [2, 3, 'Py', '10', 1, 'SQL', 5.5, True, 3, 'John', None, 7]
​
# Sum all numeric values
total_sum = sum(item for item in data_list if isinstance(item, (int, float)))
​
# Display the result
print("Sum of numeric values:", total_sum)
​
Sum of numeric values: 22.5
Q7: Concat all str datatypes with hyphen as a delimiter
    [2, 3, 'Py', '10', 1, 'SQL', 5.5, True, 3, 'John', None, 7] 
# Define the list
data_list = [2, 3, 'Py', '10', 1, 'SQL', 5.5, True, 3, 'John', None, 7]
​
# Concatenate all string values with a hyphen as a delimiter
result = '-'.join(str(item) for item in data_list if isinstance(item, str))
​
# Display the result
print("Concatenated string:", result)
​
Concatenated string: Py-10-SQL-John
Q8 Get only odd numbers from the following list and store the numbers in new list
    li = [5, 7, 22, 97, 54, 62, 77, 23, 73, 61]
​
    i. Use loops to get the answer
   ii. Use list comprehensions
  iii. Use lambda function with filter
li = [5, 7, 22, 97, 54, 62, 77, 23, 73, 61]
​
# i. Using loops
odd_numbers = []
for num in li:
    if num % 2 != 0:
        odd_numbers.append(num)
​
print("Odd numbers (using loops):", odd_numbers)
​
# ii. Using list comprehensions
odd_numbers_comprehension = [num for num in li if num % 2 != 0]
print("Odd numbers (using list comprehensions):", odd_numbers_comprehension)
​
# iii. Using lambda function with filter
odd_numbers_filter = list(filter(lambda x: x % 2 != 0, li))
print("Odd numbers (using lambda and filter):", odd_numbers_filter)
​
Odd numbers (using loops): [5, 7, 97, 77, 23, 73, 61]
Odd numbers (using list comprehensions): [5, 7, 97, 77, 23, 73, 61]
Odd numbers (using lambda and filter): [5, 7, 97, 77, 23, 73, 61]
Q9: Write an udf to calculate the area of different shapes
​
Take shape and dimensions as arguments to udf as follows : 
​
1. square which has side
2. rectangle which has length and width
3. circle which has radius
​
The shape should be a positional argument and it's dimensions are taken as kwargs
​
Perform proper validation for the user inputs and then calculate area.
​
E.g. if shape is square, ensure kwargs has "side" and if so, then you may return the area, else display appropriate error message like "Please enter 'side' for a square"
import math
​
def calculate_area(shape, **kwargs):
    if shape == 'square':
        if 'side' in kwargs:
            side = kwargs['side']
            if side <= 0:
                return "Side length must be positive."
            return side ** 2
        else:
            return "Please enter 'side' for a square."
    
    elif shape == 'rectangle':
        if 'length' in kwargs and 'width' in kwargs:
            length = kwargs['length']
            width = kwargs['width']
            if length <= 0 or width <= 0:
                return "Length and width must be positive."
            return length * width
        else:
            return "Please enter 'length' and 'width' for a rectangle."
    
    elif shape == 'circle':
        if 'radius' in kwargs:
            radius = kwargs['radius']
            if radius <= 0:
                return "Radius must be positive."
            return math.pi * (radius ** 2)
        else:
            return "Please enter 'radius' for a circle."
    
    else:
        return "Unsupported shape. Please use 'square', 'rectangle', or 'circle'."
​
# Example usage
print(calculate_area('square', side=5))        # 25
print(calculate_area('rectangle', length=4, width=3))  # 12
print(calculate_area('circle', radius=3))      # 28.274333882308138
print(calculate_area('square'))                  # Please enter 'side' for a square.
print(calculate_area('rectangle', length=4))    # Please enter 'length' and 'width' for a rectangle.
print(calculate_area('triangle'))                # Unsupported shape. Please use 'square', 'rectangle', or 'circle'.
​
25
12
28.274333882308138
Please enter 'side' for a square.
Please enter 'length' and 'width' for a rectangle.
Unsupported shape. Please use 'square', 'rectangle', or 'circle'.
Q10: write a UDF to check if a number is prime or not.
def is_prime(num):
    if num <= 1:
        return False
    for i in range(2, int(num ** 0.5) + 1):
        if num % i == 0:
            return False
            return True
number = 21
if is_prime(number):
    print(f"{number} is a prime number.")
else:
    print(f"{number} is not a prime number.")
21 is not a prime number.
Q11. Write a program that takes a string and returns reversed string. i.e. if input is "abcd123" output should be "321dcba"
def reverse_string(s):
    """Return the reversed string."""
    return s[::-1]
​
# Example usage
input_string = "abcd123"
reversed_string = reverse_string(input_string)
print("Reversed string:", reversed_string)
​
Reversed string: 321dcba