# BMI Calculator Using Python

## Project Overview

This project is a beginner-level Python analytical project developed using **Jupyter Notebook through Anaconda Navigator**.

The objective was to build a simple BMI calculator that accepts a user's weight and height, calculates their Body Mass Index (BMI), and classifies the resulting value into a corresponding BMI category.

The project demonstrates foundational Python programming concepts that form part of my broader data-analysis skill set.

---

## Objectives

The project was designed to:

* Collect user input using Python.
* Convert input into numerical values.
* Perform mathematical calculations.
* Calculate BMI using the pounds/inches BMI formula.
* Apply conditional logic to classify BMI.
* Display an interpretable result.
* Practise Python programming within a Jupyter Notebook environment.

---

## Tools Used

| Tool               | Purpose                       |
| ------------------ | ----------------------------- |
| Python             | Programming and analysis      |
| Jupyter Notebook   | Development environment       |
| Anaconda Navigator | Python environment management |

### Python Concepts

* Variables
* User input
* Data types
* Type conversion
* Arithmetic operators
* Conditional statements
* Formatted output
* Basic data validation concepts

---

## BMI Formula

The project uses the following formula for weight measured in pounds and height measured in inches:

[
BMI = \frac{Weight \times 703}{Height^2}
]

---

## Python Implementation

```python
Weight = int(input('Enter your weight in pounds: '))
height = int(input('Enter your height in inches: '))

BMI = (Weight * 703) / (height * height)

print(BMI)
```

### Example

```text
Enter your weight in pounds: 141
Enter your height in inches: 70

20.22918367346939
```

The result can be rounded for presentation:

```python
print(f'Your BMI is {BMI:.1f}')
```

Output:

```text
Your BMI is 20.2
```

---

## BMI Classification

The calculated BMI is classified using conditional logic:

```python
if BMI <= 18.5:
    print('Underweight')
elif BMI < 25:
    print('Healthy weight')
elif BMI < 30:
    print('Overweight')
elif BMI < 35:
    print('Class 1 Obesity')
elif BMI < 40:
    print('Class 2 Obesity')
else:
    print('Severe Obesity')
```

For the example above:

```text
BMI = 20.2
Classification = Healthy weight
```

---


## Key Learning Outcomes

### 1. Working with Variables

The project demonstrates how variables can store information for subsequent calculations.

```python
Weight = 141
height = 70
```

### 2. Type Conversion

The `int()` function converts user input from text into an integer.

```python
Weight = int(input(...))
```

This is important because mathematical operations require appropriate numerical data types.

### 3. Mathematical Computation

Python was used to implement the BMI formula through multiplication and division.

### 4. Conditional Logic

The `if`, `elif`, and `else` statements were used to classify the calculated BMI.

### 5. Result Interpretation

The project demonstrates how a numerical output can be transformed into a meaningful category using predefined thresholds.

---


## Skills Demonstrated

**Python | Jupyter Notebook | Anaconda Navigator | Data Types | Variables | Mathematical Operations | Conditional Logic | Data Interpretation**

---

## Conclusion

The BMI Calculator demonstrates my ability to use Python to collect, process, analyse, and interpret numerical information.

Although the project uses a relatively simple calculation, it provides a foundation for more advanced Python-based analytical workflows.

**Input → Processing → Analysis → Interpretation**

This project forms part of my growing data analytics portfolio and reflects my progression toward using Python for practical data analysis.
