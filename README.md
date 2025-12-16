This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic dataset to extract meaningful insights using statistical methods and visualizations. The analysis helps understand data patterns, relationships between variables, and key factors affecting passenger survival.

________________________________________________________________

--> Objective
	•	Understand the structure and quality of the dataset
	•	Identify trends, patterns, and relationships
	•	Detect missing values and outliers
	•	Prepare insights for further predictive modeling

________________________________________________________________

--> Tools & Technologies
	•	Python
	•	Pandas – Data manipulation and analysis
	•	Matplotlib – Data visualization
	•	Seaborn – Statistical data visualization
	•	Jupyter Notebook

________________________________________________________________

--> Dataset Information
	•	Dataset Name: Titanic (train.csv)
	•	Records: 891 passengers
	•	Features: 12 columns
	•	Target Variable: Survived

Key Features:
	•	Pclass – Passenger class
	•	Sex – Gender
	•	Age – Age of passenger
	•	Fare – Ticket fare
	•	SibSp, Parch – Family information

________________________________________________________________

--> Exploratory Data Analysis Steps

 1) Data Understanding
	•	Used info() and describe() to inspect data types, missing values, and statistical summary.

 2) Handling Missing Values
	•	Identified missing values in Age and Embarked columns.

 3) Univariate Analysis
	•	Histograms for Age distribution
	•	Boxplot for Fare to detect outliers

 4) Bivariate Analysis
	•	Survival comparison by Gender
	•	Survival comparison by Passenger Class
	•	Scatter plot between Age and Fare

 5) Multivariate Analysis
	•	Pairplot for feature relationships
	•	Correlation heatmap for numerical features
