# Lab Manual — Python Programming Laboratory

This document lists the full set of experiments for the Python Programming Laboratory
course, intended as a quick-reference syllabus.

## 1. Python Environment and Basic Programming

**Objectives:**
- Set up and verify a working Python environment.
- Understand variables, data types, and type conversion.
- Use input/output functions for interactive programs.
- Apply arithmetic, relational, logical, and assignment operators.

**Concepts:** Installing Python and running scripts (`python file.py`), Variables and dynamic typing, Built-in data types: `int`, `float`, `str`, `bool`, `complex`, Type conversion: `int()`, `float()`, `str()`, `input()` and `print()`, formatted strings (f-strings), Operators: arithmetic, relational, logical, bitwise, assignment

**Tasks:**
1. Write a program to swap two numbers without using a third variable.
2. Take a person's name and age as input and print a formatted greeting.
3. Convert temperature from Celsius to Fahrenheit and vice versa.
4. Calculate simple interest given principal, rate, and time from user input.
5. Demonstrate the difference between `/` and `//` and `%` operators with examples.

## 2. Decision Making and Conditional Programs

**Objectives:**
- Use `if`, `elif`, and `else` to control program flow.
- Design nested and chained conditional logic.
- Apply conditionals to real-world decision problems.

**Concepts:** `if`, `elif`, `else` statements, Nested conditionals, Comparison chaining (`0 < x < 10`), Ternary (conditional) expressions, Truthy/falsy values in Python

**Tasks:**
1. Check whether a number is positive, negative, or zero.
2. Determine if a year is a leap year.
3. Build a simple grading system that converts marks to letter grades.
4. Check if a triangle is valid given three sides, and classify it (equilateral/isosceles/scalene).
5. Build a basic calculator that performs +, -, *, / based on user choice.

## 3. Iteration and Looping Techniques

**Objectives:**
- Use `for` and `while` loops for repetitive tasks.
- Control loop execution using `break` and `continue`.
- Apply nested loops for pattern generation and searching.

**Concepts:** `for` loops with `range()`, strings, and iterables, `while` loops and loop-and-a-half patterns, `break`, `continue`, and `else` clause on loops, Nested loops

**Tasks:**
1. Print the multiplication table of a given number.
2. Generate the Fibonacci series up to N terms.
3. Check whether a number is prime; print all primes below N.
4. Print number/star patterns (pyramid, triangle) using nested loops.
5. Sum digits of a number repeatedly until a single digit remains.

## 4. Functions and Modular Programming

**Objectives:**
- Define and call functions with parameters and return values.
- Understand default, keyword, and variable-length arguments.
- Understand variable scope (local vs global).
- Write recursive functions.

**Concepts:** `def`, parameters, return values, Default arguments, keyword arguments, `*args`, `**kwargs`, Local vs global scope, the `global` keyword, Recursion and base cases, Lambda functions

**Tasks:**
1. Write a function to compute factorial (iterative and recursive versions).
2. Write a function that accepts any number of arguments and returns their average.
3. Write a recursive function for the Fibonacci sequence.
4. Demonstrate variable scope with a counter function using `global`.
5. Write a function that returns multiple values (e.g., min, max, average of a list).

## 5. String Processing and Pattern Operations

**Objectives:**
- Apply built-in string methods for text processing.
- Perform slicing and indexing on strings.
- Search, replace, and format strings effectively.

**Concepts:** String indexing and slicing, Common methods: `.upper()`, `.lower()`, `.strip()`, `.split()`, `.join()`, `.replace()`, `.find()`, String formatting: f-strings, `.format()`, `%` operator, Palindrome checking, anagram checking, Basic regular expressions (`re` module) — optional/advanced

**Tasks:**
1. Check whether a given string is a palindrome (ignore case and spaces).
2. Count vowels, consonants, digits, and spaces in a string.
3. Check whether two strings are anagrams of each other.
4. Reverse each word in a sentence while keeping word order.
5. Write a program to count word frequency in a paragraph.

## 6. Lists, Tuples and Set Operations

**Objectives:**
- Create, index, and slice lists and tuples.
- Apply list comprehensions for concise data transformations.
- Use set operations to solve membership and uniqueness problems.

**Concepts:** List creation, indexing, slicing, mutability, Tuple immutability and packing/unpacking, List comprehensions, Set operations: union, intersection, difference, symmetric difference, Common methods: `.append()`, `.sort()`, `.reverse()`, `.pop()`

**Tasks:**
1. Remove duplicates from a list while preserving order.
2. Find the second largest and second smallest number in a list.
3. Given two lists, find their union, intersection, and difference using sets.
4. Use a list comprehension to generate a list of squares of even numbers from 1 to 50.
5. Rotate a list left/right by k positions.

## 7. Dictionary and Data Organization

**Objectives:**
- Create and manipulate dictionaries for key-value data.
- Work with nested dictionaries to model structured data.
- Apply dictionary comprehensions and common methods.

**Concepts:** Dictionary creation, access, update, deletion, Methods: `.keys()`, `.values()`, `.items()`, `.get()`, `.update()`, Nested dictionaries, Dictionary comprehensions, Merging dictionaries

**Tasks:**
1. Build a student record system using nested dictionaries (roll no -> {name, marks}).
2. Count the frequency of each character in a string using a dictionary.
3. Merge two dictionaries; on key conflict, sum the values.
4. Given a dictionary of items and prices, compute the total bill.
5. Invert a dictionary (swap keys and values) safely.

## 8. Problem Solving Using Python

**Objectives:**
- Apply searching and sorting algorithms manually (without built-ins).
- Solve counting and mathematical problems using logical thinking.
- Combine control flow, functions, and data structures to solve problems.

**Concepts:** Linear search and binary search, Bubble sort / selection sort, GCD/LCM, Armstrong numbers, perfect numbers, Frequency counting problems

**Tasks:**
1. Implement linear search and binary search on a sorted list.
2. Implement bubble sort and selection sort from scratch.
3. Find GCD and LCM of two numbers.
4. Check whether a number is an Armstrong number / perfect number.
5. Find the most frequently occurring element in a list.

## 9. Exception Handling and Robust Programs

**Objectives:**
- Handle runtime errors gracefully using `try`/`except`.
- Use `else` and `finally` clauses appropriately.
- Create and raise custom exceptions.

**Concepts:** `try`, `except`, `else`, `finally`, Catching specific exception types (`ValueError`, `ZeroDivisionError`, `TypeError`, etc.), Raising exceptions with `raise`, Defining custom exception classes

**Tasks:**
1. Write a safe division function that handles `ZeroDivisionError` and `TypeError`.
2. Validate user input for age (must be a positive integer); keep prompting until valid.
3. Create a custom exception `InsufficientBalanceError` for a simple ATM withdrawal simulator.
4. Read a list of strings and safely convert each to int, collecting errors instead of crashing.
5. Demonstrate the use of `finally` to always close a resource (simulate with a print statement).

## 10. File Handling and Data Persistence

**Objectives:**
- Read from and write to text files.
- Work with CSV files for structured data storage.
- Understand file modes and use context managers (`with`).

**Concepts:** File modes: `r`, `w`, `a`, `r+`, `with open(...) as f:` context managers, Reading line-by-line vs whole file, The `csv` module: `reader`, `writer`, `DictReader`, `DictWriter`

**Tasks:**
1. Write a program to create a text file, write a few lines, then read and display them.
2. Count the number of words and lines in a text file.
3. Append a new record to an existing text file (e.g., a simple log).
4. Write a list of dictionaries (student records) to a CSV file, then read them back.
5. Search a text file for a keyword and print matching lines with line numbers.

## 11. Object-Oriented Programming in Python

**Objectives:**
- Define classes and create objects.
- Use constructors (`__init__`) and instance/class attributes.
- Apply inheritance, method overriding, and encapsulation basics.

**Concepts:** `class`, `__init__`, `self`, Instance vs class attributes/methods, Inheritance and `super()`, Method overriding and polymorphism, Encapsulation with naming conventions (`_protected`, `__private`), Dunder methods: `__str__`, `__repr__`, `__eq__`

**Tasks:**
1. Create a `BankAccount` class with deposit, withdraw, and balance-check methods.
2. Create a `Shape` base class with subclasses `Circle` and `Rectangle` overriding an `area()` method.
3. Add a class attribute to count how many objects of a class have been created.
4. Implement `__str__` and `__repr__` for a `Student` class.
5. Demonstrate encapsulation using a private attribute with getter/setter methods.

## 12. Working with Libraries and Modules

**Objectives:**
- Use standard library modules such as `math`, `random`, and `datetime`.
- Create and import a user-defined module.
- Understand `import`, `from ... import`, and module namespaces.

**Concepts:** `import module`, `from module import name`, aliasing with `as`, `math` module: `sqrt`, `pow`, `factorial`, constants, `random` module: `randint`, `choice`, `shuffle`, `datetime` module: current date/time, formatting, `timedelta`, Writing and importing your own `.py` module

**Tasks:**
1. Use the `math` module to solve a quadratic equation (real roots only).
2. Simulate rolling a die 10 times using `random`, and report the frequency of each face.
3. Print the current date/time and calculate the number of days until a given future date.
4. Create a custom module `mymath.py` with `add`, `subtract`, `multiply`, `divide` functions and import it here.
5. Generate a random password of a given length using `random` and `string`.

## 13. Data Analysis Using NumPy

**Objectives:**
- Create and manipulate NumPy arrays.
- Perform indexing, slicing, and reshaping on arrays.
- Apply aggregation and filtering operations for basic data analysis.

**Concepts:** Creating arrays: `np.array`, `np.arange`, `np.zeros`, `np.ones`, `np.linspace`, Array indexing, slicing, boolean masking, Reshaping: `.reshape()`, `.flatten()`, Aggregations: `.sum()`, `.mean()`, `.std()`, `.min()`, `.max()`, Vectorized operations vs Python loops

**Tasks:**
1. Create a 1D array of 20 numbers and reshape it into a 4x5 matrix.
2. Given an array of exam scores, filter and print scores above the mean.
3. Compute row-wise and column-wise sums of a 2D array.
4. Normalize an array (scale values to the 0-1 range).
5. Compare execution time of a vectorized NumPy sum vs a Python `for` loop sum on a large array.

## 14. Data Analysis Using Pandas

**Objectives:**
- Create and explore pandas Series and DataFrames.
- Filter, sort, and aggregate tabular data.
- Handle missing data and perform groupby operations.

**Concepts:** `pd.Series`, `pd.DataFrame` creation from dicts/lists/CSV, Selecting data: `.loc[]`, `.iloc[]`, boolean filtering, Sorting, `.describe()`, `.groupby()`, `.agg()`, Handling missing values: `.isnull()`, `.fillna()`, `.dropna()`, Reading/writing CSV with `pd.read_csv` / `.to_csv`

**Tasks:**
1. Create a DataFrame of student records and filter students scoring above 75.
2. Sort a DataFrame by a chosen column, ascending and descending.
3. Group sales data by category and compute total and average sales per category.
4. Handle a dataset with missing values: identify and fill them appropriately.
5. Read a CSV file into a DataFrame and produce a summary report using `.describe()`.

## 15. Data Visualization Using Matplotlib

**Objectives:**
- Create line, bar, scatter, histogram, and pie charts.
- Customize plots with titles, labels, legends, and colors.
- Choose the right chart type for a given dataset.

**Concepts:** `matplotlib.pyplot` basics: `plot`, `bar`, `scatter`, `hist`, `pie`, Titles, axis labels, legends, `plt.show()` / `plt.savefig()`, Subplots with `plt.subplots()`, Choosing chart types for categorical vs numerical vs proportional data

**Tasks:**
1. Plot a line chart of temperature readings over 7 days.
2. Plot a bar chart comparing sales of 5 products.
3. Create a scatter plot showing the relationship between study hours and exam scores.
4. Plot a histogram of a list of exam scores to show their distribution.
5. Create a pie chart showing the market share of 4 companies.

