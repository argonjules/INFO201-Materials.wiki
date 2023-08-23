# Overview
In this assignment, you will be analyzing two datasets about carbon emissons produced by different counties in the world. You will be creating different plots to help support stories about the unequal production of carbon between countries. 

This homework is designed to test your data wrangling and visualization skills. By the end of this assignment you should be able to do the following: 

* Clean and Join multiple datasets
* Create, manipulate, and aggregate data frames 
* Create and customize plots using the ggplot2 library 

**Reminder -- This is an INDIVIDUAL assignment!**

# Assignment Background 
In this assignment you will be looking to understand regional and economic differences with respect to carbon footprint across multiple counties. As part of this work, you'll sometimes aggregate your data using the World Bank's economic groups: High Income, Upper Middle Income, Lower Middle Income, and Low Income. To get an idea of which countries belong to each of those categories, see this atlas from the world bank:

![image](https://github.com/argonjules/INFO201-Materials/assets/6754096/01f1d3a4-e4ce-412a-974e-904da1732e98)

Another way to understand what these income groups mean for each person, is to think about these categories in terms of what a typical person earns. Low Income represents countries where a significant number of people live in extreme poverty (i.e. people who earn less than $2 USD a day). Lower Middle Income represents countries where a significant number of people live just above poverty, earning around $2 ~ $8 a day -- meaning a typical family can meet their basic needs, but through illness or a bad growing season could fall into poverty. Upper middle income means a significant number of people earn roughly between $8 ~ $32 per day -- meaning a typical family can somewhat comfortably meet their needs and can afford to buy things beyond basic needs. High Income represents countries where people earn more than $32 a day -- meaning a typical family can afford to save even a little bit of money and can buy consumer goods. 

# Instructions 
Your assignment can be accessed in this GitHub repo which contains four files: "climate.r", "report.Rmd",  "country_data.csv", and "geographies.csv". You'll be adding your code for this assignment in the "climate.r" file. For each question/prompt in the "climate.r" file, write the necessary code to calculate the answer. For grading, it's important that you store your answers in the variable names listed with each question in `backtics`. Make sure you DO NOT hardcode values unless specified to do so in the instructions! 

You can only use functions from base R and the libraries (stringr, dplyr, and ggplot2) provided in the homework files -- you may not use any other external libraries! You also **cannot use the pipe operator (i.e. %>% ) on this homework assignment**! 

When you are done writing your code, add your variables to the "report.Rmd" file based on the instructions in the file. Then knit your markdown file to generate a "report.html" file that shows all of your plots in the correct locations. You will submit your report.html file along with your code.

## Datasets Overview
You will be working with two datasets on this homework assignment. The first dataset (i.e. country_df stored in "country_data.csv") was collected by the United Nations/World Bank and includes information on select countries across the world from the last century. 

The table below describes each of the columns present in your dataset:  


Column | Description | Data Type
-- | -- | --
country | Country Name | String
Year | Year | Integer
Population | number of people that live in that country in that year (as reported to the UN) | String
Carbon_Footprint_percapita | Represents the national Carbon Emissions per person (i.e. per capita) as measured using Carbon Footprint. Carbon Footprint is measured as carbon dioxyde equivalent (CO2e) from all human activities (including domestic and production emissions, private and public investment, deforestation and land-use change). | Numeric
Gini_index | Gini index is a measurement of income inequality. A score of 0 would mean everyone within that country earns roughly the same amount where as a score of 1 would mean maximum possible inequality.  Meaning, contras with scores closer to 1 have more extreme income inequality - and lower scores represent more equal countries. | Numeric
life_expectancy_years | life expectancy per each country measured in years | Numeric
median_income_perhousehold | median household income per each country | Numeric
deaths_natural_disasters | Total number of deaths from all natural disasters excluding epidemics | Numeric

Your second dataset (i.e. geo_df stored in "geographies.csv") is also from the World Bank and describes several key geographic features abut each country: 

Column | Description | Data Type
-- | -- | --
geo | abbreviation of each country | String
name | the name of the country | String
four_regions | Four regions each country can belong to: Americas, Africa, Europe, and Asia | String
eight_regions | Eight regions each country can belong to -- broken out from the four regions above. | String
Latitude | Decimal for latitude | Numeric
Longitude | Decimal for longitude | Numeric
income.groups | four income groups from the World Bank, see the assignment description for more details. | String


