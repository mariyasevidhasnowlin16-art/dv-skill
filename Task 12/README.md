Task 12: Automobile Data Visualization – Performance & Pricing Trade-Offs
1. Project Overview
This project focuses on analyzing and visualizing automobile data to understand the relationship between vehicle performance, fuel efficiency, technical specifications, and pricing.

Using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn, different visualizations and statistical analyses are performed to identify patterns and relationships in automobile characteristics.

2. Dataset
Dataset Name: Automobile Dataset (Preprocessed)

The dataset contains automobile specifications and features such as:

Manufacturer (Make)
Fuel Type
Engine Type
Engine Size
Horsepower
Curb Weight
Body Style
City MPG
Highway MPG
Price
3. Objectives
Analyze the relationship between horsepower and automobile price.
Compare automobile prices across different body styles.
Examine average prices based on fuel type and engine type.
Calculate combined fuel efficiency (MPG).
Calculate the power-to-weight ratio.
Identify correlations between automobile technical specifications.
Compare automobile manufacturers based on average price, horsepower, and fuel efficiency.
Understand the trade-off between vehicle performance and fuel efficiency.
4. Technologies and Libraries Used
Python
Pandas – Data manipulation and analysis
NumPy – Numerical calculations
Matplotlib – Data visualization
Seaborn – Statistical data visualization
Google Colab – Development environment
5. Data Analysis and Visualizations
5.1 Dataset Overview
Displays the first five records, dataset dimensions, column names, data types, numerical columns, categorical columns, and feature availability.

5.2 Horsepower vs Price
A scatter plot is used to analyze the relationship between automobile horsepower and price, with different fuel types represented using colors. image

5.3 Price Distribution Across Body Styles
A box plot compares automobile prices across different body styles and helps identify price variations. image

5.4 Average Price by Fuel Type and Engine Type
A bar chart displays the average automobile price based on fuel type and engine type. image

5.5 Combined MPG and Power-to-Weight Ratio
Two new features are calculated:

Combined MPG: Average of city MPG and highway MPG.

Power-to-Weight Ratio: Horsepower divided by curb weight.

5.6 Correlation Heatmap
A correlation heatmap is created to understand the relationships between engine size, horsepower, vehicle dimensions, weight, fuel efficiency, power-to-weight ratio, and price. image

5.7 Brand-Level Analysis
Automobile manufacturers are compared based on:

Average Price
Average Horsepower
Average Combined MPG
A bar chart visualizes the average automobile price by manufacturer. image

5.8 Performance vs Fuel Efficiency
A scatter plot compares power-to-weight ratio and combined MPG. Fuel types are represented using different colors, while bubble sizes represent automobile prices. image

6. Key Outcomes
Identified the relationship between horsepower and automobile pricing.
Compared price variations across different body styles.
Analyzed pricing differences based on fuel and engine types.
Calculated additional performance and fuel-efficiency features.
Examined correlations among automobile specifications.
Compared manufacturers based on pricing and performance.
Visualized the trade-off between vehicle performance and fuel efficiency.
7. How to Run the Project
Open Google Colab.
Upload the Python file.
Upload the preprocessed Automobile dataset.
Update the dataset file path if required.
Install the required libraries if they are not already available.
Run all cells to generate the analysis and visualizations.
8. Conclusion
This project provides a detailed analysis of automobile performance, fuel efficiency, and pricing using data visualization techniques. The visualizations help understand how different automobile specifications are related to price and efficiency. The analysis also provides insights into manufacturer-level pricing and performance comparisons, supporting a better understanding of automobile market characteristics.
