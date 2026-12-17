# Average Monthly Temprature Anomaly Prediction Using Prophet

An end-to-end time series machine learning project aiming to predict future monthly temprature anomalies based on historical data. It covers data analysis, model training, evaluation, and deployment on streamlit for live interaction.

## Live Demo

[Try the Streamlit Application](https://data-science-intern-code-capstone4.streamlit.app/)

## Problem Statement

Predicting future monthly temprature anomalies can be a useful way to understanding long-term climate change, also benefit agricultural workers and planners, as well as supoort energy planning. So given in this project we have historical temprature anomalies starting from 1880's and it is related to a reference baseline (for eg. 20th centrury average). (Temprature anomalies here refers to the difference between observed average temprature compared against a reference baseline).

## DataSet

The DataSet can be found here: (https://github.com/abelm19/Oeson_Data_Science_Training_Repository/blob/main/Global_Temp%20-%20Global_Temp.csv.csv) It contains information about monthly temprature anomalies(Jan - Dec) as well as seasonal anomalies(SON, DJF, MAM, JJA), it also has annual mean temprature anomaly(J - D) also (D - N)

## Technologies Used

- Python
- Pandas
- Matplotlib
- Numpy
- Scikit-learn
- Jupyter Notebook
- Streamlit
- Tableau

## Machine Learning Workflow

1. Data Collection and Cleaning
   - Load historical temprature anomaly dataset
   - Inspect for missing values, irregular values
   - Fill in missing values via interpolation
   - Handle outliers

2. Data Analysis
   - Time series plots to see the trend in anomaly temprature values
   - Correlation heatmap to understand different temprarure anomalies and their relationships
     
3. Model Development
   - Develop a time series model such as Facebook Prophet for predicting future monthly temprature anomalies
     
4. Model evaluation
   - Evaluating the model using RMSE by predicting a chronological test set(by using chronological train/test splits)
     
5. Deployment
   - Deployment of the project on user-friendly streamlit web-app.
   - Users can select the year and month and the model can make predictions.

## Results

The Prophet model was evaluated 

| Metric | Score |

| RMSE | to be verified  |

## Installation 

Clone the repository: 

```bash
git clone https://github.com/abelm19/Oeson_Data_Science_Training_Repository.git

cd Oeson_Data_Science_Training_Repository
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Limitations
- Limited data scope only 1880 - 2024


## Potential Future Improvements
- Trying different time-series forecasting models such as ARIMA
- Improve streamlit user interface

## Author

Abel Metek

- [LinkedIn](https://www.linkedin.com/in/abelmetek/)
- [GitHub](https://github.com/abelm19)
