# Mirii Muto Harayama - Data Analysis Portfolio

## About

Hi, I'm Mirii! I am a junior data analyst graduated from Royal Statistical Society (RSS)-accredited program at Datamix data science school located in Tokyo, Japan.

I have an analytical background in political science and economics. I have developed a strong foundation in political science and economics and a passion for using data to uncover meaningful insights. I am excited to bring my technical and analytical skills to the field of social sciences.

During my studies, I especially worked on data analysis on social matters such as economic development and poverty alleviation, and honed my ability to work with complex data and developed a keen eye for identifying patterns and trends. I believe data analytics to be a powerful tool to uncover the facts and lead to effective countermeasures to solve social problems. I am always looking for opportunities to expand my knowledge and skills.

In my free time, I enjoy cooking, doing Japanese tea ceremonies, reading comic books, and watching anime!

[My CV](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/1ccb119f5d938060fdc645ca2e5cf83cbc5c7dd0/Resume_Mirii%20Harayama.pdf) in pdf.

This is a repository to showcase skills, share projects and track my progress in Data Analytics / Data Science related topics.


## Table of Contents
- [About](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#about)
  
- [Portfolio Projects](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#portfolio-projects)
  - Python
    - [Critical Factors for Financial Resilience of Low-income Households in Kenya](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#Critical-Factors-for-Financial-Resilience-of-Low-income-Households-in-Kenya)
  - R
    - [Factors Associated with Under-Five Mortality Across Countries](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#Factors-Associated-with-Under-Five-Mortality-Across-Countries)
  - SPSS
    - [Regional Factors of Healthy Life Expectancy in Japan](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#Regional-Factors-of-Healthy-Life-Expectancy-in-Japan)
  - Excel / Google Sheets

      
- [Education](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#education)

- [Data Analytics and Data Science Training](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#Data-Analytics-and-Data-Science-Training)

- [Skills](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#skills)
  
- [Certificates](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#certificates)
  
- [Contact](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#contacts)



## Portfolio Projects
In this section I will list data analytics projects briefly describing the technology stack used to solve cases.

### Critical Factors for Financial Resilience of Low-income Households in Kenya
**English Code:** [`Kenya_Financial_Resilience_Factors.ipynb`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Kenya_Financial_Resilience_Factors.ipynb)（English Code is AI-translated from Japanese Code : [`ケニア低所得者の金融レジリエンス分析.ipynb`](https://github.com/miriimuto/Data_Analysis_Portfolio_Japanese/blob/main/%E3%82%B1%E3%83%8B%E3%82%A2%E4%BD%8E%E6%89%80%E5%BE%97%E8%80%85%E3%81%AE%E9%87%91%E8%9E%8D%E3%83%AC%E3%82%B7%E3%82%99%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B9%E5%88%86%E6%9E%90.ipynb)
)

**Dataset:** [`microdata_2024_raw.csv.zip`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/da7fd5ba26ffb5fead573082fea2e5a07cbbfae9/microdata_2024_raw.csv.zip)

**Goal:** To determine what factors contribute the most to the financial resilience of lower-income individuals in Kenya by logistic regression analysis.

**Description:** The project focused on analyzing 283 respondents from the bottom 60% of income in Kenya from the World Bank Global Findex database. The dataset included 20 indicators such as attribute variables including gender, age, and education, and finance related variables including mobile money use and save. 

The dependent variable was defined as the ability to cover living expenses for at least two months after losing the main source of income. 

After cleaning the data and engineering variables, I conducted exploratory data analysis (EDA) and fitted a logistic regression model. Then, assessed the final model using regression coefficients and 90% confidence intervals, discussing why identified variables were selected. 

**Skills:** dataset construction, data cleaning & preprocessing, feature engineering, exploratory data analysis (EDA), hypothesis testing, data visualization, logistic regression.

**Technology:** Python, Pandas, Numpy, Seaborn, Matplotlib, Statsmodels, Sklearn.

**Results:** In the final model, remittances（sending money to family or friends), borrowing (borrowing money from family or friends), natural disaster experience, and internet use were associated with resilience.


### Factors Associated with Under-Five Mortality Across Countries

**English Code:** [`Under_Five_Mortality_Factors.ipynb`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/154d18d7eb53577501fa0ba74aed9a92617cb519/Under_Five_Mortality_Factors.ipynb)（English Code is AI-translated from Japanese Code : [`世界の乳幼児死亡率の要因分析.ipynb`](https://github.com/miriimuto/Data_Analysis_Portfolio_Japanese/blob/a0599c70329a66874b4e96e1a18344bdd33d1815/%E4%B8%96%E7%95%8C%E3%81%AE%E4%B9%B3%E5%B9%BC%E5%85%90%E6%AD%BB%E4%BA%A1%E7%8E%87%E3%81%AE%E8%A6%81%E5%9B%A0%E5%88%86%E6%9E%90.ipynb)
)

**Dataset:** [`unicef96.csv`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/unicef96.csv)

**Goal:** The goal is to identify factors associated with under-five mortality by applying multiple regression analysis.

**Description:** Using UNICEF 145 country-level data on under-five mortality from 1995–1996, this analysis examines 8 factors and identifies that associate with child mortality. The project includes the following steps: EDA using a scatterplot matrix to examine the relationships among variables and the outcome; assessment of linearity through simple regression models for selected independent variables; multiple regression analysis; model refinement through multicollinearity checks and regression diagnostics; fitting multiple models, including models with log-transformed variables; and model selection.

**Skills:** data loading, data cleaning, EDA (exploratory data analysis), simple linear regression (SLR), multiple linear regression (MLR), regression diagnostics, R-squared, model selection

**Technology:** Tidyverse, ggplot, GGally.

**Results:** The final model had an adjusted R² of 0.939 and maternal literacy, polio vaccination, and access to safe water were significant
predictors of under-five mortality.


### Regional Factors of Healthy Life Expectancy in Japan
**English Code:** [`Healthy_Life_Expectancy_Factors.pdf`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Healthy_Life_Expectancy_Factors.pdf)（English Code is AI-translated from Japanese Code : [`健康寿命の要因分析.pdf`](https://github.com/miriimuto/Data_Analysis_Portfolio_Japanese/blob/main/%E5%81%A5%E5%BA%B7%E5%AF%BF%E5%91%BD%E3%81%AE%E8%A6%81%E5%9B%A0%E5%88%86%E6%9E%90.pdf)
)

**Dataset:** [`Healthy Life Expectancy Analysis_data.xlsx`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Healthy%20Life%20Expectancy%20Analysis_data.xlsx)

**Goal:** To examine the average healthy life expectancy of 47 prefectures in Japan to identify potential factors contributing it through multiple regression analysis.

**Description:** 
19 independent variables were grouped into 3 categories: economic indicators, social activity indicators, and health indicators. 
This project includes the following steps: dataset merging and construction on statistical database of Japan’s Ministry of Health, Labor and Welfare, separate multiple regression analyses for each categories, a new multiple regression model using only representative variables from those analyses. 

**Skills:** dataset merging, dataset construction, data cleaning, exploratory data analysis (EDA), data visualization, correlation, multiple linear regression (MLR)

**Technology:** SPSS, Excel

**Results:** 2 MLR models were created for female and male. Employment, sports participation, and vegetable intake associated with men’s healthy life expectancy; per capita income, age at first marriage, and leisure time were significantly related to women’s.




## Education
Meiji University: 
School of Political Science & Economics - Bachelor in Economics (Apr 2018 - Mar 2023)



## Data Analytics and Data Science Training
- Datamix Data Science School（Sep 2025 - Jun 2026): Data Scientist Training Program
  - Completed Royal Statistical Society (RSS)-accredited program; completion fulfills one of the requirements for the RSS International Data Analyst qualification.
  - Coursework: data visualization, exploratory data analysis (EDA), hypothesis testing, linear and logistic regression, causal inference, principal component analysis, supervised and unsupervised learning, time-series analysis, and random forests using tools such as Python, R, SQL, Excel, and Tableau.


- FASID (Foundation for Advanced Studies on International Development)（Sep 2025）: Introduction to Statistics for International Development Practitioners
  - Completed 1-month training program studying quantitative survey design, descriptive and inferential statistics, t-tests using Excel and R.

  
- FASID (Foundation for Advanced Studies on International Development)(Sep 2024): Introduction to Qualitative Research Methods
  - Completed 1-month training program studying survey design, data collection and analysis, including interview techniques and interview guide development.



## Skills
- Programming: R, Python, SQL, HTML/CSS
- Software: Excel, SPSS, Git, Tableau



## Certificates
- [Data Scientist Training Program Completion Certificate](https://www.openbadge-global.com/api/v1.0/openBadge/v2/Wallet/Public/GetAssertionShare/OHYxT0dKUE4rYk1rejhlSytFMTc2UT09)(Jun 2026)(DataMix Data Science School)
- [Japan Statistical Society Certificate Grade 2](https://www.openbadge-global.com/api/v1.0/openBadge/v2/Wallet/Public/GetAssertionShare/dFR5aDZDOWFMZGh5UDZ3QXU2NUJwQT09) (Nov 2026)
  - regression analysis, calculus, matrix algebra, and hypothesis testing
- [SQL Essential Training](https://www.linkedin.com/in/miriimuto/?locale=en-US)(Aug 2023) (LinkedIn Learning - National Association of State Boards of Accountancy)



## Contacts
- Email: miriimuto@icloud.com
