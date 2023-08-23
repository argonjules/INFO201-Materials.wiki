# Overview
In this assignment, you will be analyzing two datasets about food access in the US.  The work you do in this assignment will help tell different stories at different levels of granularity about food desserts within the US. 

This homework is designed to test your data wrangling skills and by the end of this assignment you should be able to do the following: 

* Clean and Join multiple datasets
* Create, manipulate, and aggregate data frames 
* Understand and apply more complex numeracy tasks (mean/median/mode, percent differences, relative risk, ect.) 
* Run and write [unit tests](https://journal.r-project.org/archive/2011-1/RJournal_2011-1_Wickham.pdf) on R code. 

**Reminder -- This is an INDIVIDUAL assignment!**

# Assignment Background 

In this assignment you will be looking to understand characteristics of food deserts in the United States while also comparing regions classified as food desert with their non-food desert counterparts. For this assignment, we are going to use the US Department of Agriculture's definition of a food desert which is that a county is considered a food desert if 33% or more of the population in that county is located more than 1 mile (in urban counties) or 10 miles (in rural counties) from the nearest supermarket or large grocery store.

# Instructions 
Your assignment can be accessed in this GitHub repo which contains four files: "food.r", "food_test.r",  "food_access.csv", and "CountyCodes.csv". You'll be adding your code for this assignment in the "food.r" file. For each question/prompt in the "food.r" file, write the necessary code to calculate the answer. For grading, it's important that you store your answers in the variable names listed with each question in `backtics`. Make sure you DO NOT hardcode values unless specified to do so in the instructions! 

You can only use functions from base R and the libraries (stringr, dplyr, and testthat) provided in the homework files -- you may not use any other external libraries! 

**You also cannot use the pipe operator (i.e. %>% ) on this homework assignment!** You will lose points for each pipe operator you include in your file. 

## Datasets Overview 
You will be working with two datasets on this homework assignment. The first dataset (i.e. food_df stored in "food_access.csv") was collected by the United States Department of Agriculture’s Economic Research Service and includes some information from the 2010 US Census. 

The table below describes each of the columns present in your dataset:  

Column | Description | Data Type
-- | -- | --
County | County Name | String
Population | Population count from 2010 census | Integer
State | State Name | String
Housing.Data.Residing.in.Group.Quarters | Number of people in that county that reside in group quarters (i.e. a location that houses multiple, unrelated people, where occupants may not have privacy like a nursing home) | Numeric
Housing.Data.Total.Housing.Units | Occupied housing unit count from 2010 census | Numeric
Vehicle.Access.1.Mile | These four columns represent the total number of housing units (NOT PEOPLE) without vehicle count beyond (1, 1/2, 10, and 20) miles from nearest supermarket | Numeric
Low.Access.Numbers.Children.1.Mile | These four columns represent the number of children that live beyond (1, 1/2, 10, and 20) miles from the nearest supermarket. A child in this dataset is anyone 17 years or younger. | Numeric
Low.Access.Numbers.Low.Income.People.1.Mile | These four columns represent the number of people who are classified as low income that live beyond (1, 1/2, 10, and 20) miles from the nearest supermarket. low income is defined as anyone whose annual income is less than the federal poverty level. | Numeric
Low.Access.Numbers.People.1.Mile | These four columns represent the total population count of people living (1, 1/2, 10, and 20) miles from the nearest supermarket. | Numeric
Low.Access.Numbers.Seniors.1.Mile | These four columns represent the number of seniors living (1,1/2, 10, and 20) miles from the nearest supermarket. Senior is defined in this dataset as anyone 65 and older. | Numeric

Your second dataset (i.e. county_df stored in "CountyCodes.csv") is also from the United States Department of Agriculture’s Economic Research Service and describes the county typology (i.e. county level economic indicators). 



Column | Description | Data Type
-- | -- | --
FIPSTtxt | State-County FIPS Code ID, in text format | Integer
State | State two letter postal code abbreviation | String
County_name | County Name | String
Metro-nonmetro.status | Classification of counties by metro or nonmetro definition, where 1=metro county (Urban); 0=nonmetro county (Rural) | Boolean ( 1 = Urban, 0 = Rural)
Economic.Types | Non-overlapping economic-dependence county indicator (i.e. what industry type is the county dependent on for most of the county level income). | Integer
Economic_Type_Label | the label corresponding to the Economic.Types code: 0=Nonspecialized 1=Farm-dependent 2=Mining-dependent 3=Manufacturing-dependent 4=Federal/State government-dependent 5=Recreation | String
Low_Education | Low education county indicator. 0=no 1=yes. At least 20% or more of the residents age 25 to 64 did not have a high school diploma or equivalent. | Boolean
Low_Employment_Cnty | Low-employment county indicator. 0=no 1=yes. Less than 65% of residents age 25-64 were employed | Boolean
Pop_Loss_2010 | Population loss county indicator. 0=no 1=yes. Number of resident declined between the 1990 and 2000 censuses and also between the 2000 and 2010 censuses. | Boolean
Retirement_Dest | Retirement destination county indicator. 0=no 1=yes. Number of resident 60 and older grew by 15 percent or more | Boolean
Persistent_Poverty | Classification of counties by level of poverty over three decades, where 1=persistent poverty county; 0=all other counties; a county was classified as persistent poverty if 20 percent or more of its residents were poor as measured by the 1980, 1990, and 2000 decennial censuses and the American Community Survey 5-year estimates for 2007-11. | Boolean
Persistent_Related_Child_Poverty | Classification of counties by level of poverty over three decades, where 1=persistent related child poverty county; 0=all other counties; a county was classified as persistent related child poverty if 20 percent or more of related children under 18 years old were poor as measured by the 1980, 1990, and 2000 decennial censuses and the American Community Survey 5-year estimates for 2007-11. | Boolean

## Extra Credit
You can get up to 5 bonus points if you add unit tests to your "food_test.r" file. You must include more than one extra test to get at least 1 bonus point. Bonus points are allocated based on number and quality of tests added. The more thorough the better! 