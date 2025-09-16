# Titanic Dataset – Exploratory Data Analysis (EDA)

## 📌 Dataset
This project uses Kaggle’s [Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data) dataset.  
It contains passenger details (name, age, sex, class, family, fare, and survival status).  

- Rows: 891  
- Columns: 12  

## 📊 Visualizations
### Survival Count
![Survival Count](images/survival_count.png)

### Survival by Sex
![Survival by Sex](images/survival_by_sex.png)

### Age Distribution
![Age KDE](images/age_distribution.png)

### Fare by Class
![Fare Box](images/fare_by_class.png)

### Age & Class by Survival
![Violin](images/age_class_violin.png)

### Correlation Heatmap
![Heatmap](images/correlation_heatmap.png)

## 🔍 Insights
1. **More passengers died (~62%) than survived (~38%).**  
2. **Females had a much higher survival rate than males.**  
3. **Children had better survival chances than older adults.**  
4. **First-class passengers survived more than those in 3rd class.**  
5. **Fare is positively correlated with survival (wealthier passengers fared better).**  

## ⚙️ How to Run
1. Clone repo:
   ```bash
   git clone https://github.com/your-username/titanic-eda.git
   cd titanic-eda
