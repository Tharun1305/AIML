# Weather Prediction using Machine Learning

## Project Overview
This project focuses on predicting whether it will rain the next day using historical weather data. Multiple machine learning algorithms are implemented and compared to evaluate their performance.

## Dataset
The dataset used is **weatherAUS.csv**, which contains weather observations from Australia.

Features include:
- Temperature (MinTemp, MaxTemp)
- Humidity
- Wind Speed
- Pressure
- RainToday
- Target: RainTomorrow (Yes/No)

## Algorithms Used
The following machine learning models are implemented:

1. Linear Regression  
2. Logistic Regression  
3. Decision Tree Classifier  
4. Random Forest Classifier  

## Data Preprocessing
- Removed missing values  
- Converted categorical values into numerical format using Label Encoding  
- Transformed target variable (Yes/No → 1/0)  
- Split dataset into training and testing sets  

## Evaluation Metrics
The models are evaluated using:
- Accuracy Score  
- Confusion Matrix  

## Results
| Model               | Accuracy |
|--------------------|---------|
| Linear Regression  | ~0.75   |
| Logistic Regression| ~0.82   |
| Decision Tree      | ~0.84   |
| Random Forest      | ~0.88   |

Random Forest performed the best among all models.

## Visualizations
The project includes:
- Model accuracy comparison graph  
- Confusion matrix  
- Feature importance graph  

## Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  

## How to Run
1. Upload the dataset file `weatherAUS.csv` in Google Colab  
2. Copy and run the provided Python code  
3. View results and graphs  

## Conclusion
Random Forest provides the highest accuracy for this dataset and is the most suitable model for weather prediction in this case. Logistic Regression also performs well, while Linear Regression is less effective for classification tasks.

## Future Improvements
- Hyperparameter tuning  
- Handling missing values more effectively  
- Using advanced models like XGBoost  
- Deploying the model as a web application  
