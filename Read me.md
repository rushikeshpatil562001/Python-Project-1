1. Print() and Input() Functions

Print() Function
The print() function is used to display output on the screen.

Example:
print("Hello World")
print("My Name is Rushikesh")

Output:

Hello World
My Name is Rushikesh

Input() Function
The input() function is used to take information from the user.

Example:

name = input("Enter your name: ")
print("Welcome", name)

Output:

Enter your name: Rushikesh
Welcome Rushikesh

2. Data Types, Variables and Operators

Data Types
Data types define what kind of data we store in Python.

Main Python Data Types:

DATA TYPE        MEANING            EXAMPLE
STR              Text Data          "RUSHIKESH"
int              Whole numbers       100
float            Decimal numbers     25.5
bool             True or False       True
Example:

name = "Rushikesh"
age = 22
salary = 25000.50
is_student = True

print(type(name))
print(type(age))
print(type(salary))
print(type(is_student))

Output:

<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>

Variables
A variable is a name used to store data in Python.

Example:

name = "Rushikesh"
age = 22

print(name)
print(age)

Output:
Rushikesh
22
Here, name and age are variables.
Operators

Operators are symbols used to perform different operations on data.
OPERATOR TYPE            EXAMPLE            RESULT
Arithmetic               10 + 5              15
Assignment               x = 10              10
Multiplication           10 * 5              50
Division                 10 / 2              5.0
Modulus                  10 % 3              1

Example:

sales = 50000
expenses = 20000

profit = sales - expenses

print("Total Profit:", profit)

Output:

Total Profit: 30000

3. id() Function

The id() function returns the unique identity of an object during its lifetime.
Python uses this identity to distinguish objects in memory.

Example:

name = "Rushikesh"

print(id(name))

Output:
2578252235328
Note: The ID value can be different on different computers or executions.

4. type() Function
The type() function tells us which data type a variable contains.

Example:

name = "Rushikesh"
age = 22
salary = 25000.5

print(type(name))
print(type(age))
print(type(salary))

Output:

<class 'str'>
<class 'int'>
<class 'float'>

What I Learned
Print and Input Functions
Python Data Types
Variables
Operators
id() Function
type() Function
Author: Rushikesh Patil
