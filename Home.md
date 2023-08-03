#**## **Welcome to the Food Price App wiki!****

This is a machine learning project undertaken with the main aim of building a platform for forecasting food prices in South Sudan, data for the 
project was obtained from the  Humanitarian Data Exchange (HDX) which is an open source platform for sharing data across humanitarain organisations, The Cross Industry Standard Process for Data Mining (CRISP-DM) was adopted as the methodology to guide the implementation of  this project through out the project in a number of times guidance where sought from CRISP-DM website found [here](https://www.datascience-pm.com/crisp-dm-2/) Hence the following steps where undertaken to complete the project;-

1. Business understanding – What does the business need?
2. Data understanding – What data do we have / need? Is it clean?
3. Data preparation – How do we organize the data for modeling?
4. Modeling – What modeling techniques should we apply?
5. Evaluation – Which model best meets the business objectives?
6. Deployment – How do stakeholders access the results?

The description of the above steps in the context of this project is as follows.

A. Business problem/ solution description.

After more than 20 years of civil war which ended in 2005 and further out break of civil war back in 2013, South Sudan is one of the most food insecured Countries in Africa, according to [IPC](https://www.ipcinfo.org/)  which rate countries according to their food security status, South Sudan is currently at IPC level 4  which indicates an emeregency situation, the food security situation is further amplified by climatic factors such as flooding which has reduced agricultural outputs and hence a heavy reliance on imported foods.

 As a result of this problem many humanitarian actors currently play a crucial role in finding solutions to this problem, these actors include international organizations such as the World Food Programme, World Bank, NGOS and the government of South Sudan. To achieve their goals,The stakeholders relay heavily on data sharing , The World Food Programme for example is an active contributor of data to the Humanitarian Data Exchange portal, the organization uploads data on food prices on monthly bases to the platform , an example of this data can be found on this [link](https://data.humdata.org/dataset/wfp-food-prices-for-south-sudan) . 
The Data is uploaded on either excel or csv format,  however the data has many missing values, lack visuals and analysis to help communicate information better to the stakeholders.

The goal of this project is to develop a machine learning model that will learn from the data on food prices submitted by the World Food Programme to better communicate data and forecast food prices. This can be achieve through data cleaning, featuring engineering, machine learning model training and building a dashboard to show essesntial visualizations and model deployment to forecast food prices in the future to better prepare organization respond to food situation in the country

B. Data understanding

As stated earlier on the data was obtained from the HDX website from this [link](https://data.humdata.org/dataset/4f48c45b-1a20-4478-b62d-bf637b8d4666/resource/5a3e103d-f352-41f6-94e9-acaad13c66a5/download/wfp_food_prices_ssd.csv) The data was ingested into a pandas data structure and a series of processing steps were followed, the format of the data and number of records, exploratory steps were outlined in the jupyter notebook uploaded [here](https://colab.research.google.com/drive/1f5L5fBSePfbjkpZ47X8LBW1tsMiS4O0H?usp=sharing)

C. Data Preparation

The data for the project was obtained from the Humanitarian data exchange data portal, the following methods were used to clean the data prior to model building,
these includes;-

* **Variable indentification:**
After ingesting the data into a pandas dataframe, various methods supplied by the pandas library such as head(), tail() and info() were used to identify and describe the dataset to gain an understanding of the main characteristics of the data. independent dataset where differentiated from the dependent data, and their defalut data types identified for possible conversion to appropriate data types in subsequest steps

* **Univariate analysis:**
In this step each individual variable was analysed using visializations to study its distribution in reference to the mean (numerical variabes), the methods used in these steps including graphs and descriptive statistics.

* **Bivariate Analysis:**
In the univariate analysis, the relations between different variables was further studied with emphasis on how dependent (target) variable
relate to the independent variables, this was curial in indentification of variables that have strong correlation with the traget variable.

* **Missing Value Treatment:**
During the initial steps, missing values were identified, most were replaced using the mode (for categorical variables) and mean (For Numerical variables). Some rows with multiple missing values were deleted.

* **Detecting outliers:**
Using statistical tools such as boxplot various outliers were identified and removed to reduce instances of bias being introduced to the model.

D. Modelling:

The target column consisted of numerically continous variables, hence it was a regression problem, two regression techniques/algorithms were tried, these include RandomizedSearchCV and RandomForestRegressor after evaluation, RandomForestRegressor was found to be more accurate with the dataset and was used to build a modelfor the data.

E. Evaluation

Two main evaluation methods were used to analyse the accuracy of each model, these methods include mean_squared_log_error, mean_absolute_error, and r2_score the result of the evaluations shows the choosen model performing  between 79 to  83% accuracy.

F. Deployment

After evaluation the model was packaged using the joblib library. the packaged model was later uploaded to git hub, a dashboard was built using python and equally uploaded to github, streamlit was used as the visulization library.  the project can be viewed [here](https://foodpriceapp.streamlit.app/).

The code for the dashboard was uploaded to githup and can be accessed [here](https://github.com/nicholaswanipaul/Food_Price_App/tree/main) 

conclusion:
Generally, the project was time consuming and requires more time, the dashboard needs further improvement forexample the visualization can be improved 
to look beautiful and more other visualizations can be added. the whole dashboard can equally be made dynamic forexample to allow display of data for specific state, town or market.

Lastly, I learned alot while doing this project, I will continue to focus to improve my skills in data science given the resources availed to us by ADS
and I thank you madam JOY for the great insights during the 3 months training with ADS. 
