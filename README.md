# house-price-prediction using Machine Learning 
This implementation predicts house prices using a Linear Regression model.
The model analyzes various features such as income, house age, number of rooms, number of bedrooms, and population to estimate the price of a house.
The implementation is developed using Python in Jupyter Notebook

📊 Dataset
The dataset used is housing.csv containing 5000 entries and the following features:
Avg. Area Income
Avg. Area House Age
Avg. Area Number of Rooms
Avg. Area Number of Bedrooms
Area Population
Price (Target Variable)
Address
The Address column was removed because it is a categorical feature and does not contribute to price prediction.

⚙️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Jupyter Notebook

🧠 Machine Learning Model
The model used in this implementation is Linear Regression.
Steps followed:
Data loading using pandas
Data preprocessing
Removing irrelevant categorical features
Splitting dataset into training and testing sets
Training Linear Regression model
Predicting house prices
Evaluating model using R² Score and Mean Absolute Error
Visualizing predicted vs actual prices

📈 Results
The model predicts house prices with good accuracy.
A scatter plot was used to compare actual vs predicted house prices, showing that most predictions follow the expected trend.

