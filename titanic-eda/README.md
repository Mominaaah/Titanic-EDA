# 🚢 Titanic EDA Project  

## 📌 Project Overview  
This project explores the famous Titanic dataset to discover survival patterns using **Exploratory Data Analysis (EDA)**.  
The focus is on cleaning the data, handling missing values, and creating meaningful visualizations to understand survival trends.  

## 📂 Dataset  
- **Source:** [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic)  
- **Size:** 891 passengers, 12 features  

## 🛠️ Tools & Libraries  
- Python  
- Pandas, NumPy (Data Cleaning & Analysis)  
- Matplotlib, Seaborn (Visualizations)  

## 🔍 Steps Performed  
1. **Data Cleaning**  
   - Filled missing `Age` with median  
   - Filled missing `Embarked` with mode  
   - Dropped `Cabin` (too many missing values)  

2. **Summary Statistics**  
   - Average age: ~30 years  
   - About **38% of passengers survived**  
   - Fare distribution showed strong class differences  

3. **Exploratory Visualizations**  
   - Survival Rate by **Gender**  
   - Survival Rate by **Passenger Class**  
   - Age Distribution by Survival  
   - Correlation Heatmap  
   - Survival by **Port of Embarkation**  

## 📊 Key Insights  
- 👩 Women had much higher survival rates than men  
- 🎩 1st class passengers were more likely to survive  
- 🧒 Children had relatively better survival chances  
- 🚢 Passengers from **Cherbourg** had the highest survival rate  

## ✅ Conclusion  
The Titanic dataset reveals strong survival biases based on **gender, class, and port of embarkation**.  
This project demonstrates the power of EDA in uncovering meaningful patterns from real-world datasets.  
