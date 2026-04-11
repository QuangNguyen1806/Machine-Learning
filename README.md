## Dataset:
Student Exam Performance (20 features, 6607 examples) [[link]](<https://www.kaggle.com/datasets/grandmaster07/student-exam-performance-dataset-analysis>)  
- Approximately 3% of rows have missing data  
- Data is heavily biased towards low scores  

## Prediction task:
Classify students based on 12 grade brackets, as shown below
| Numeric score | Letter grade |
| ------------- | ------------ |
| 97 or more    | A+           |
| 93-96         | A            |
| 90-92         | A-           |
| 87-89         | B+           |
| 83-86         | B            |
| 80-82         | B-           |
| 77-79         | C+           |
| 73-76         | C            |
| 70-72         | C-           |
| 67-69         | D+           |
| 63-66         | D            |
| 62 or less    | F            |

## Models and transformations:
- Logistic regression (learn rate 0.2, 1000 iterations)
  - No transformation
  - …
- Support vector machine
  - No transformation
  - …
- K nearest neighbors
  - No transformation
  - …


