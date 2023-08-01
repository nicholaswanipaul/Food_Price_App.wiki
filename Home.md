### **Welcome to the Food_Price_App wiki!**

This is a machine learning project, the project was undertaken with the main aim of building a platform for forecasting food prices in South Sudan, data for the 
project was obtained from the  Humanitarian Data Exchange (HDX) which is an open platform for sharing data across crises and organisations. The methodogy adopted 
in implementing this project was based on the Cross Industry Standard Process for Data Mining (CRISP-DM). Hence the following steps where undertaken
to complete the project;-

1. Business understanding – What does the business need?
2. Data understanding – What data do we have / need? Is it clean?
3. Data preparation – How do we organize the data for modeling?
4. Modeling – What modeling techniques should we apply?
5. Evaluation – Which model best meets the business objectives?
6. Deployment – How do stakeholders access the results?

The description of the above steps in the context of this project is as follows.

A. Business problem/ solution description.
After more than 20 years of civil war which ended in 2005 and further out break of civil war back in 2013, South Sudan is one of the most food insecured 
Countries in Africa, according to https://www.ipcinfo.org/ which rate countries according to their food security status, South Sudan is currently in IPC level 4 
which indicates an emeregency situation. the food security situation amplified by climatic factors such as flooding which has reduced agricultural outputs and
hence a heavy relaince on imported foods.

As a result of this problem many humanitarian actors currently play a crucial role in finding solutions to this problem, these actors include international
Organizations such as the World Food Programme, World Bank, NGOS and the government of South Sudan. To achieve their goals,The stakeholders relay heavily on
data sharing , The World Food Programme forexample is an active contributor of data to the Humanitarian Data Exchange, the organization uploads data on
food prices on monthly bases to the platform , an example of this data can be found on this
link https://data.humdata.org/dataset/wfp-food-prices-for-south-sudan. The Data is uploaded on either excel or csv format, 
however the data has many missing values, lack visuals and analysis to help communicate infoirmation better to the stakeholders.

The goal of this project is to develop a machine learning model that will learn from the data on food prizes submitted by the World Food Programme 
to better communicate data and forecast food prices. This can be achieve through data cleaning, featuring engineering,
machine learning model training and building a dashboard to show essesntial visualizations and model deployment to 
forecast food prices in the future to better prepare oranization respond to food situation in the country

B. Data understanding
As stated earlier on the data was obtained from the HDX website from this link 
 https://data.humdata.org/dataset/4f48c45b-1a20-4478-b62d-bf637b8d4666/resource/5a3e103d-f352-41f6-94e9-acaad13c66a5/download/wfp_food_prices_ssd.csv
The data was ingested into a pandas data structure and a series of processing steps were followed,
the format of the data and number of records, exploratory steps were outlined in the jupyter note booked uploaded with is report.

C. Data Preparation.
The data for the project was obtained from the Humanitarian data exchange data portal, the following methods were used to clean the data prior to model building,
these includes;-

Variable indentification
After ingesting the data into a pandas dataframe, various methods supplied by the pandas library such as head(), tail() and info() were used
to identify and describe the dataset to gain an understanding of the main characteristics of the data. independent dataset where differentiated 
from the dependent data, and their defalut data types identified for possible conversion to appropriate data types in subsequest steps

Univariate analysis
In this step each individual variable was analysed using visializations to study its distribution in reference to the mean (numerical variabes), the methods 
used in these steps including graphs and descriptive statistics.

Bivariate Analysis
In the univariate analysis, the relations between different variables was further studied with emphasis on how dependent (target) variable
relate to the independent variables, this was curial in indentification of variables that have strong correlation with the traget variable.

Missing Value Treatment
During the initial steps, missing values were identified, most where replaced using the mode (for categorical variables) and mean (For Numerical variables). Some 
rows with multiple missing values were deleted.

Detecting outliers
Using statistical tools such as boxplot various outliers were identified and removed to reduce instances of bias being introduced to the model.

D. Modelling
The target column consisted of numerically continous variables, hence it was a regression problem, two regression techniques were tried, these include 
RandomizedSearchCV and RandomForestRegressor after evaluation, RandomForestRegressor was found to be more accurate with the dataset and was used to build a model
for the data.

E. Evaluation
Two main evaluation methods were used to analyse the accuracy of each model, these methods include mean_squared_log_error, mean_absolute_error, and r2_score
the result of the evaluations shows the choosen model performing at  83% accuracy.

F. Deployment
After evaluation the model was packaged using the joblib library. the packaged model was later uploaded to git hub, a dashboard was built using python and equally 
uploaded to github, streamlit was used as the visulization library.  the project can be viewed here. https://foodpriceapp.streamlit.app/
