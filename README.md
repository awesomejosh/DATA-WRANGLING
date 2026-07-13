# DATA-WRANGLING
WEB CLEANING AND SCRAPING REPOSITORY
Contents
ABSTRACT	3
1. Introduction	4
2. Methodology	4
2.1 Data Extraction	4
2.2 Data Cleaning	5
2.3 Feature Engineering	5
2.4 Visualization	5
3. RESULTS	6
4. Discussion	6
5. Conclusion	6
REFERENCES	7


 
ABSTRACT
This project demonstrates the application of data cleaning, feature engineering, and visualization techniques using Python’s pandas and matplotlib libraries. Raw book data containing prices and ratings was extracted into a DataFrame and exported as a CSV file. Cleaning procedures included converting price strings into numerical values and mapping textual ratings into integers. Feature engineering introduced a categorical variable distinguishing book as “Affordable” (price < £20) or “Expensive” (price ≥ £20), enabling comparative analysis of average ratings across categories. Visualizations, including a pie chart of affordability distribution and a bar chart of average ratings, provided clear insights into consumer preferences. The project highlights the importance of preprocessing and feature engineering in transforming raw data into meaningful, interpretable results suitable for further analysis.

 

1. Introduction
The purpose of this project is to demonstrate practical skills in data wrangling, feature engineering, and visualization using Python’s pandas and matplotlib libraries. The dataset consists of book records with attributes such as price and rating, which require cleaning and transformation before analysis.
The project follows a structured workflow:
1.	Extract and store data in a DataFrame.
2.	Clean and standardize values.
3.	Engineer new features for categorization.
4.	Perform statistical analysis.
5.	Visualize results using charts.

2. Methodology
2.1 Data Extraction
•	Imported the dataset into a pandas DataFrame.
•	Exported the cleaned dataset into a CSV file for reproducibility.
import pandas as pd
import matplotlib.pyplot as plt

# Load dataset
df = pd.read_csv("books.csv")

# Export to CSV
df.to_csv("cleaned_books.csv", index=False)

2.2 Data Cleaning
1.	Convert Prices to Numeric
o	Removed currency symbols (e.g., £) and converted values to floats.
2.	df['Price'] = df['Price'].str.replace('£','').astype(float)
3.	Map Ratings to Numerical Values
o	Converted textual ratings (e.g., "Three", "Five") into integers.
4.	rating_map = {"One":1, "Two":2, "Three":3, "Four":4, "Five":5}
5.	df['Rating'] = df['Rating'].map(rating_map)

2.3 Feature Engineering
1.	Categorize Books by Price
o	Created a new column Category with values "Affordable" if price < £20, otherwise "Expensive".
2.	df['Category'] = df['Price'].apply(lambda x: 'Affordable' if x < 20 else 'Expensive')
3.	Calculate Average Ratings by Category
4.	avg_ratings = df.groupby('Category')['Rating'].mean()
5.	print(avg_ratings)

2.4 Visualization
1.	Pie Chart: Affordable vs. Expensive Books
2.	df['Category'].value_counts().plot.pie(autopct='%1.1f%%', colors=['lightblue','orange'])
3.	plt.title("Proportion of Affordable vs Expensive Books")
4.	plt.show()
 
5.	Bar Chart: Average Ratings by Category
6.	avg_ratings.plot(kind='bar', color=['lightblue','orange'])
7.	plt.title("Average Ratings by Category")
8.	plt.ylabel("Average Rating")
9.	plt.show()
 

3. RESULTS
•	Data Cleaning: Prices successfully converted to numerical values; ratings mapped to integers.
•	Feature Engineering: Books categorized into "Affordable" and "Expensive".
•	Analysis: Average ratings computed for each category.
•	Visualization: Pie chart shows distribution of affordability; bar chart illustrates rating differences.

4. Discussion
The cleaning process ensured that all numerical fields were consistent and ready for analysis. Feature engineering provided meaningful categories that allowed comparison between affordability and customer ratings. Visualizations offered clear insights into the dataset, highlighting whether affordability correlates with higher ratings.
This workflow demonstrates the importance of data preprocessing in enabling reliable analysis and visualization.

5. Conclusion
The project successfully:
•	Extracted and exported data into a structured format.
•	Cleaned and standardized values.
•	Engineered new features for categorization.
•	Produced statistical insights and visualizations.
The cleaned dataset and visual outputs provide a foundation for further exploration, such as predictive modeling or recommendation systems.

REFERENCES
•	McKinney, W. (2017). Python for Data Analysis. O’Reilly Media.
•	Han, J., Kamber, M., & Pei, J. (2011). Data Mining: Concepts and Techniques. Morgan Kaufmann.
•	Rahm, E., & Do, H. H. (2000). Data cleaning: Problems and current approaches. IEEE Data Engineering Bulletin, 23(4), 3–13.











Contents
ABSTRACT	4
1. INTRODUCTION	5
2. METHODOLOGY	5
2.1 Data Preparation	5
2.3 Analysis	6
2.4 Visualization	6
3. RESULTS	7
4. DISCUSSION	7
5. CONCLUSION	7
REFERENCES	8



 


ABSTRACT
This project applies data cleaning and analysis techniques to a customer orders dataset containing attributes such as Order ID, Customer Name, Order Date, Product Category, Quantity, Price, Total Amount, and Country. The dataset includes missing values, duplicate records, and inconsistent formatting. Cleaning procedures involved imputing missing values, removing duplicates, and standardizing categorical entries. Analytical tasks aggregated total revenue by product category and identified the top three countries by revenue. Visualizations using bar charts provided clear insights into sales distribution. The project demonstrates the importance of preprocessing in ensuring reliable analysis and decision-making.

















1. INTRODUCTION
Data quality issues such as missing values, duplicates, and inconsistent formatting are common in real-world datasets. This project focuses on cleaning and analyzing a Customer Orders Dataset to prepare it for meaningful insights.
Objectives:
•	Handle missing values in the Total Amount column.
•	Remove duplicate rows.
•	Standardize country names for consistency.
•	Aggregate revenue by product category.
•	Identify and visualize the top three countries by revenue.

2. METHODOLOGY
2.1 Data Preparation
•	Imported dataset into a pandas DataFrame.
•	Exported cleaned dataset into a CSV file for reproducibility.
import pandas as pd
import matplotlib.pyplot as plt

# Load dataset
df = pd.read_csv("customer_orders.csv")


2.2 Data Cleaning

1.	Handle Missing Values
o	Filled missing Total Amount values using:
[ \text{Total Amount} = \text{Quantity} \times \text{Price} ]
2.	df['Total Amount'] = df['Total Amount'].fillna(df['Quantity'] * df['Price'])
3.	Remove Duplicates
4.	df = df.drop_duplicates()
5.	Standardize Country Formatting
o	Converted inconsistent entries (“usa”, “U.S.A.”, “United States”) to "USA".
6.	df['Country'] = df['Country'].str.upper().replace({'U.S.A.':'USA','UNITED STATES':'USA'})

2.3 Analysis
1.	Aggregate Revenue by Product Category
2.	category_revenue = df.groupby('Product Category')['Total Amount'].sum()
3.	Top 3 Countries by Revenue
4.	country_revenue = df.groupby('Country')['Total Amount'].sum().nlargest(3)

2.4 Visualization
1.	Bar Chart: Revenue by Product Category
2.	category_revenue.plot(kind='bar', color='skyblue')
3.	plt.title("Total Revenue by Product Category")
4.	plt.ylabel("Revenue")
5.	plt.show()

6.	Bar Chart: Top 3 Countries by Revenue
7.	country_revenue.plot(kind='bar', color='orange')

8.	plt.title("Top 3 Countries by Revenue")
9.	plt.ylabel("Revenue")
10.	plt.show()
   

3. RESULTS
•	Missing Values: All missing Total Amount entries resolved.
•	Duplicates: Removed duplicate records.
•	Standardization: Country names unified to "USA".
•	Revenue Insights: 
o	Bar chart shows revenue distribution across product categories.
o	Top three countries by revenue identified and visualized.

4. DISCUSSION
The cleaning process ensured dataset integrity by addressing missing values and duplicates. Standardizing categorical entries eliminated inconsistencies that could distort aggregation. Revenue analysis revealed key product categories and countries contributing most to sales. Visualizations provided clear insights, supporting business decision-making.

5. CONCLUSION
The project successfully:
•	Cleaned and standardized the dataset.
•	Aggregated and visualized revenue by product category.
•	Identified top-performing countries by revenue.

This workflow highlights the importance of data preprocessing in enabling accurate and actionable insights.


REFERENCES
•	McKinney, W. (2017). Python for Data Analysis. O’Reilly Media.
•	Han, J., Kamber, M., & Pei, J. (2011). Data Mining: Concepts and Techniques. Morgan Kaufmann.
•	Rahm, E., & Do, H. H. (2000). Data cleaning: Problems and current approaches. IEEE Data Engineering Bulletin, 23(4), 3–13.




