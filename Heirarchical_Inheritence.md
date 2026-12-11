# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```python
# Program to demonstrate hierarchical inheritance

class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("--- Employee Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("--- Patient Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


# Input for Employee
print("Enter Employee details")
e_name = input("Name: ")
e_age = int(input("Age: "))
e_id = input("Employee ID: ")
e_dept = input("Department: ")

# Input for Patient
print("\nEnter Patient details")
p_name = input("Name: ")
p_age = int(input("Age: "))
p_id = input("Patient ID: ")
p_disease = input("Disease: ")

emp = Employee(e_name, e_age, e_id, e_dept)
pat = Patient(p_name, p_age, p_id, p_disease)

print()
emp.getEmployeeDetails()
print()
pat.getPatientDetails()
```
## Sample Output
```
Enter Employee details
Name: Ravi
Age: 30
Employee ID: E101
Department: Finance

Enter Patient details
Name: Meena
Age: 45
Patient ID: P202
Disease: Fever

--- Employee Details ---
Name: Ravi
Age: 30
Employee ID: E101
Department: Finance

--- Patient Details ---
Name: Meena
Age: 45
Patient ID: P202
Disease: Fever
```
## Result
```
Thus, the Python program to demonstrate hierarchical inheritance by inputting and displaying Employee and Patient details was written and executed successfully, and the output was verified.

```
