# Life Expectancy and GDP: Exploratory Data Analysis

## Project Overview

This project explores the relationship between life expectancy and GDP across six countries between 2000 and 2015.

Using a dataset containing economic and life expectancy data, I performed exploratory data analysis to investigate how these variables changed over time and whether higher GDP was associated with higher life expectancy.

The analysis focuses on visualising trends within individual countries and comparing the relationship between GDP and life expectancy across countries.

## Technologies Used

- **Python** – Data analysis and visualisation
- **Jupyter Notebook** – Development and documentation
- **pandas and NumPy** – Data exploration and transformation
- **Matplotlib and Seaborn** – Data visualisation

## Dataset and Analysis

The dataset contains annual GDP and life expectancy figures for six countries:

- Chile
- China
- Germany
- Mexico
- United States of America
- Zimbabwe

The data covers the period from 2000 to 2015, allowing comparisons between countries and changes over time.

I began by examining the structure of the dataset and calculating descriptive statistics for each country.

I then explored the relationship between GDP and life expectancy through several visualisations:

- Scatter plots for individual countries to investigate trends over time.
- A combined scatter plot to compare the countries.
- A logarithmic transformation of GDP to make the differences in economic scale easier to visualise.

## Key Findings

The analysis suggested a general positive relationship between GDP and life expectancy within several of the countries studied, although the strength and pattern of this relationship varied.

Life expectancy also generally increased over time, suggesting that other factors, such as improvements in healthcare and living conditions, may contribute to these trends.

Comparisons between countries showed that higher total GDP does not necessarily correspond to higher life expectancy. For example, Chile demonstrated a similar or higher life expectancy than the United States despite having a substantially smaller economy.

### Final Visualisation

![Life expectancy versus log GDP](life_exp_vs_gdp.png)

The logarithmic transformation makes it easier to compare countries with very different GDP values while retaining the overall relationship between the variables.

## Limitations and Future Improvements

There are several limitations to consider when interpreting these findings:

- **Total GDP versus GDP per capita:** Total GDP reflects the size of an economy rather than the average economic resources available per person. GDP per capita may provide a more meaningful comparison.
- **Correlation versus causation:** An observed relationship between GDP and life expectancy does not establish that changes in GDP directly cause changes in life expectancy.
- **Limited scope:** The analysis covers only six countries over a 16-year period, so the findings may not represent wider global trends.

Future analysis could include more countries, GDP per capita, and additional variables such as healthcare expenditure or education levels.

## Conclusion

This project provided practical experience in exploratory data analysis, descriptive statistics, data transformation and visualisation.

The findings suggest that GDP and life expectancy are often positively associated within countries, but that total economic output alone does not explain differences in life expectancy between countries.

The project also highlighted the importance of considering how variables are measured and how visualisations can influence the interpretation of data.

## Further Reading

I also wrote a short blog post discussing this analysis in more detail:

[Read the accompanying Medium article](https://medium.com/@stanley.flinton/exploratory-data-analysis-of-gdp-and-life-expectancy-in-six-different-countries-from-2000-2015-4d3a4f0e96e5?sharedUserId=stanley.flinton)
