# Implementation-of-Decision-Tree-Regressor-Model-for-Predicting-the-Salary-of-the-Employee

## AIM:
To write a program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm:

1. Import the required libraries such as Pandas and DecisionTreeRegressor.
2. Create a dataset containing employee experience and salary.
3. Separate the input (Experience) and output (Salary) variables.
4. Train the Decision Tree Regressor model using the dataset.
5. Predict the employee's salary based on experience and display the output.

## Program:
```
/*
Program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.
Developed by: BHARGAVI S
RegisterNumber:212225230033
*/
```
```
import pandas as pd
from sklearn.tree import DecisionTreeRegressor

# Create dataset
data = {
    'Experience': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
    'Salary': [20000, 25000, 30000, 35000, 40000,
               45000, 50000, 55000, 60000, 65000]
}

df = pd.DataFrame(data)

print("Employee Salary Dataset:")
print(df)

# Input and output
X = df[['Experience']]
y = df['Salary']

# Create and train model
model = DecisionTreeRegressor(random_state=0)
model.fit(X, y)

print("\nModel Training Completed Successfully")

# Predict salary
experience = pd.DataFrame({'Experience': [6]})
prediction = model.predict(experience)

print("\nEmployee Experience:", 6, "Years")
print("Predicted Salary:", prediction[0])
```
## Output:
<img width="730" height="586" alt="image" src="https://github.com/user-attachments/assets/bfbaca74-ec44-4cbf-99a3-0a649276f378" />



## Result:
Thus the program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee is written and verified using python programming.
