Analysis of Medical Insurance Costs:

This project visualizes and analyzes a dataset of medical insurance costs to uncover key factors that influence charges. The analysis uses pandas for data manipulation, and matplotlib and seaborn for visualization.

Dataset Description:
The dataset, insurance.csv, contains 1,338 rows of data representing individuals and their insurance details. It serves as a basis for understanding how different personal attributes correlate with medical insurance charges.

The columns included in the dataset are:

age: Age of the primary beneficiary (in years).

sex: Gender of the beneficiary (male or female).

bmi: Body mass index, a measure of body fat based on height and weight.

children: Number of children covered by the insurance plan.

smoker: Whether the beneficiary is a smoker (yes or no).

region: The beneficiary's residential area in the US (northeast, southeast, southwest, northwest).

charges: The individual medical costs billed by the health insurance

Data Visualizations:
 Here are the visualizations created to explore the dataset's characteristics and relationships.

 Matplotlib Visualizations:

 a. Histogram of Age
 ![Histogram of Age](matplotlib_age_histogram-1.png)

 b. Scatter Plot of BMI vs. Charges
 ![Scatter plot of BMI vs Charges](matplotlib_bmi_charges_scatter-1.png)

 c. Bar Chart of Smokers vs. Non-smokers
 ![Bar Chart of Smokers vs. Non-smokers](matplotlib_smoker_barchart-1.png)

 d. Pie Chart of Regions
 ![Pie chart of region](matplotlib_region_piechart-1.png)

 e. Box Plot of Charges by Number of Children
 ![Box Plot of Charges By Number of Childern](matplotlib_charges_by_children_boxplot-1.png)


 Seaborn Visualizations:

 a. Distribution of Charges
 ![Distribution Of charges](seaborn_charges_distribution-1.png)

b. Count Plot of Sex
![Count Plot of Sex](seaborn_sex_countplot_updated-1.png)

c. Box Plot of Charges vs. Smoker
![Box Plot of Charges vs. Smoker](seaborn_charges_vs_smoker_boxplot_updated-1.png)

d. Violin Plot of Age vs. Sex
![Violin Plot of Age vs. Sex](seaborn_age_vs_sex_violinplot_updated-1.png)

e. Heatmap of Correlation Matrix
![Heatmap of Correlation Matrix](seaborn_correlation_heatmap-1.png)



Key Insights from Visualizations:

Here are the primary insights drawn from analyzing the graphs:

Smoking is the Strongest Predictor of High Charges
The box plot comparing smokers and non-smokers shows a dramatic difference. Smokers have significantly higher and more varied insurance charges. The median charge for smokers is substantially greater than even the highest charges for non-smokers. This is the most impactful factor in the dataset.

Charges Increase with Age
The scatter plot of BMI vs. Charges, colored implicitly by other factors, reveals three distinct bands of costs that trend upward. As confirmed by the correlation heatmap (correlation of 0.30), insurance charges consistently increase as a person's age increases.

Higher BMI Leads to Higher Charges
The same scatter plot and the correlation matrix (correlation of 0.20) show a clear positive relationship between BMI and charges. While the trend is present for everyone, it is particularly pronounced for smokers. Individuals with a higher BMI generally pay more for insurance, and this effect is amplified if they also smoke.

Most People Have Lower Insurance Costs
The distribution plot for charges is heavily right-skewed. This indicates that the majority of individuals have relatively low medical charges, while a smaller number of people incur very high costs, which pull the average up.

Demographics are Evenly Distributed
The visualizations for sex, region, and children show that the dataset is fairly balanced.

The number of males and females is nearly equal.

The four regions are represented almost evenly.

Most beneficiaries have few or no children, with the number of people decreasing as the number of children increases.

These balanced distributions ensure that the insights drawn for key factors like smoking and age are not biased by demographic imbalances.