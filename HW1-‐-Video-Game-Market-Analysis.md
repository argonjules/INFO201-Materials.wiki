# Overview
In this assignment you will be analyzing a dataset about video games sales between the years 2004 and 2010.  The work you do in this assignment will help tell different stories about the video game industry -- each of which come together to tell a larger story around "What makes a blockbuster video game?". 

This homework is designed to test your foundational programming skills and by the end of this assignment you should be able to do the following: 

* Write and apply variables and functions
* Create and manipulate foundational data structures (lists, vectors, and data frames)
* Understand and apply basic numeracy tasks (mean/median, percents, rates of change, ect.) 
* Run [unit tests](https://journal.r-project.org/archive/2011-1/RJournal_2011-1_Wickham.pdf) on R code. 

**Reminder -- This is an INDIVIDUAL assignment!**

# Assignment Background 
Your assignment is divided into 4 sections: "Background Math", "Examining Trends Over Time", "Examining Sales and Market Share" and finally "Diving in with One Video Game". Each section corresponds to a different story you can tell using this dataset! The analysis you do in your homework was designed to support each of these stories below. Make sure you read these ahead of time to understand why we ask you to do certain tasks in the homework. 


## 1. Background Math
The video game industry is fairly large overall -- with many unique titles released in the early 2000s. Most of these games are published by only a handful of major publishers -- some of which are also the manufacturers of the consoles themselves. 

## 2. Examining Trends Over Time
The release cycle of video games tends to be "spiky". The release of major non-hand held consoles will often spark a rapid increase in the release of new video game titles. But as interest wanes over the years, markedly fewer games are released between console releases. Take, for example, the number of games released shortly before and well after 2006 -- the year Nintendo released the Wii, Sony released the Playstation 3, and Microsoft released the Xbox 360. Next time a company announces a new console, expect a huge increase in the number of games released 1-2 years after the release of a console -- but don't expect this trend to last! 

## 3. Examining Sales and Market Share 
In the video game industry, only a few titles are responsible for the majority of overall game sales.  In fact, video game sales tend to follow the Pareto distribution (i.e. a very unequal distribution where 80% of overall sales revenue is from 20% of video games). Very few video games will ever be a "blockbuster", but those that do tend to share two key features -- they are more likely than not to have been published by a AAA studio (especially a studio that also makes the console hardware) and they are more likely to be sequel within an existing franchise.  

## 4. Diving into one Video Game 
One of the downsides to markets that follow the Pareto distribution is that non-blockbuster games have a tendency to be declared a "flop" even if their performance was on par with similar games. You can see this problem in the dataset when you examine the performance of the game "[Fire Emblem: Radiant Dawn](https://en.wikipedia.org/wiki/Fire_Emblem:_Radiant_Dawn)" (a sequel game to one your professor's [favorite video games](https://en.wikipedia.org/wiki/Fire_Emblem:_Path_of_Radiance)) which despite decent sales,  was rumored to be the game that nearly killed the franchise

# Instructions 
Your assignment can be accessed in this GitHub repo, which contains three files: "market.r", "market_test.r", and "2013_Video_Games_Dataset.csv". You'll be adding your code for this assignment in the "market.r" file. For each question/prompt in the "market.r" file, write the necessary code to calculate the answer. For grading, it's important that you store your answers in the variable names listed with each question in `backtics`. Make sure you DO NOT hardcode values unless specified to do so in the instructions! 

You can only use functions from base R and the libraries (stringr and testthat) provided in the homework files -- you may not use other external libraries!

## Dataset Overview 
The dataset was collected by an economics researcher trying to understand what characteristics about a video game make it more likely to become a blockbuster title. The table below describes each of the columns present in your dataset: 


Column | Description | Data Type | Example
-- | -- | -- | --
Console | The name of the console that this particular game was released for. Note that the dataset contains multiple copies of the same game, released for different consoles. | String | "Nintendo DS"
Title | The full title of this game | String | "Super Mario 64 DS"
US Sales (millions) | The total sales made on this game in the US, measured in millions of dollars. | Decimal | 4.69
YearReleased | The year the game was released | Integer | 2004
Publisher | The list of publishers who created this game. Note that many games have multiple publishers | String | "Nintendo Australia Pty., Ltd., Nintendo Co., Ltd., Nintendo of America Inc., Nintendo of Europe GmbH"
Genre | The list of genres that this game belongs to. | String | "Action"
Sequel | Whether this game is a sequel to another game. Sequel can also mean whether a game is part of a lager franchise versus being a direct narrative sequel. | Boolean - 0 is False; 1 is True | 1
Re-release | Whether this game is a re-release of an earlier one. | Boolean - 0 is False; 1 is True | 1
Usedprice | A typical "used" price for this game (i.e. previously returned and sold), measured in dollars. | Decimal | 24.95
Review Score | Metacritic review score (per cent) | Decimal | 85
RatingE | Whether the ESRB rating for this game is E (for Everyone) | Boolean - 0 is False; 1 is True | 1
RatingT | Whether the ESRB rating for this game is T (for Teen) | Boolean - 0 is False; 1 is True | 0
RatingM | Whether the ESRB rating for this game is M (for Mature). | Boolean - 0 is False; 1 is True | 0

## Running & Testing Your Code 

Before you test or re-run your code, make sure you first clear the environment in RStudio. To do so, click the broom icon under the Environment tab (shown in the screenshot below in the red box)

![image](https://github.com/argonjules/INFO201-Materials/assets/6754096/e7880c91-b318-4565-89ba-91de1b39cf32)

Then run your assignment file using the "source" button. Make sure you understand the differences between source versus run -- they do very different things! 

For testing your code, we provide a unit-test file called "market_test.r". To run this test file, just uncomment the last line of code in your "market.r" file. Then when you "source" your assignment file, your code will automatically run the test file!

# Grading 
Keep in mind, this assignment will be auto-graded. You need to follow the exact instructions in the assignment file!

When I grade these assignments, I will be testing your code against a different version of the dataset that you will be using and with more tests than is provided in your unit test file. Your code should pass the unit tests provided, but do not assume that just because your code passed the provided tests that you will receive a 100. 

Before you submit your homework, make sure you test your code using the provided test file and that you clear the R environment before running the test script. 