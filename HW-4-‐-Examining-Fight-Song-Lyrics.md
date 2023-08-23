# Overview 
In this assignment, you will be analyzing a raw text dataset and then creating an interactive shiny app to explore your analysis. You will be analyzing lyrics for college fight songs for 65 universities across the US to create something similar to what [538 created](https://projects.fivethirtyeight.com/college-fight-song-lyrics/) (note that your dataset will get slightly different numbers than what is reported in that article): 

This homework is designed to test visualization and shiny skills. By the end of this assignment you should be able to do the following:

* Work and analyze raw text using the Stringr library
* Create and customize plots using the ggplot2 library 
* Create interactive shiny apps 

**Reminder -- This is an INDIVIDUAL assignment!**

# Instructions 
In this assignment you will be creating a shiny app that should look like the following (note that you can use this screenshot to double check your answers!): 

![image](https://github.com/argonjules/INFO201-Materials/assets/6754096/5bf4cb48-e201-4087-a604-f1b9a3c3dce2)

Your assignment can be accessed in GitHub repo which contains three files: "analysis.r", "app.r", and "fight_songs.csv". You'll be adding your code for this assignment in both the "analysis.r" and the "app.r" files. You should first start with the "analysis.r", and only when you are done should you start the "app.r" code. For each question/prompt both files, write the necessary code to calculate the answers or create the UI elements. For grading, it's important that you store your answers in the variable names listed with each question in `backtics` and name your input/outputIds per the instructions. Make sure you DO NOT hardcode values unless specified to do so in the instructions! 

You can only use functions from base R and the libraries (stringr, dplyr, and ggplot2) provided in the homework files -- you may not use any other external libraries! You also cannot use the pipe operator (i.e. %>% ) on this homework assignment!

## Dataset Overview 
You will be working with a smaller dataset on this homework assignment stored in "fight_songs.csv". The information about the lyrics was taken from Spotify and the information from each song was collect by 538 from the official university websites.  

The table below describes each of the columns present in your dataset:  



Column | Description | Data Type
-- | -- | --
school | name of the Univeristy | String
song_name | Name of the song | String
writers | name of the person(s) who wrote each song | String
year | the year the song was written | Numeric
student_written | Whether the song was written by a student of that university | boolean
official_song | whether the song is considered the official song for the university | boolean
contest | whether the song was created as part of a contest | boolean
bpm | the beats per minute of the Spotify song | Numeric
sec_duration | How long the song lasts per the Spotify version | Numeric
nonsense | Does the song contain nonsense or made up words in the lyrics? | Boolean
colors | Does the song contain words relating to the school colors? | Boolean
opponents | does the song specifically reference a rival team or university? | Boolean
spelling | Do song lyrics contain phrases spelling out the university name? | Boolean
Spotify_id | the id for the Spotify version of the song | String (raw text)
lyrics | The official lyrics for the song | String

