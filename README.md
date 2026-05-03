# 📊 Student Grade Calculator

This is a simple Python program that calculates a student's grade based on marks using conditional statements.

## 🚀 Features
- Takes user input for marks
- Uses if-elif-else logic
- Assigns grades (A, B, C, D)

## 💻 Code
```python
marks = int(input("Enter marks = "))

if(marks >= 90):
    grade = "A"
elif(marks >= 80):
    grade = "B"
elif(marks >= 70):
    grade = "C"
else:
    grade = "D"

print("Student grade : ", grade)
