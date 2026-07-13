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



