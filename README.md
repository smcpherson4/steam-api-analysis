# steam-api-analysis
Python code that explores public Steam data analytics, with a specific focus on Elden Ring content

An exploratory data analysis of Steam game popularity, player activity, and player achievements, built in a Jupyter Notebook using Python and the Steam Web API. The project starts with a broad look at the Steam platform and then narrows to a case study of Elden Ring.
Project Overview

Steam is one of the largest PC gaming platforms, which makes it a rich source of data on what players like and how their habits change over time. This project asks:

Which games are the most popular, based on total reviews?
Are there seasonal patterns in when popular games are released and reviewed?
How do average and peak player counts change over a game's lifetime?
What can achievement completion rates and boss data tell us about a single game, Elden Ring?

Tools and Libraries
Python 3
pandas and NumPy for data cleaning and analysis
requests for pulling data from the Steam Web API
matplotlib and seaborn for visualization
Jupyter Notebook

Analysis Steps
Collected data from the Steam Web API (player counts, achievement data) and loaded three CSV datasets.
Cleaned the data by converting release dates to datetime format, converting review columns to numeric types, and handling missing values.
Engineered features such as total reviews (positive + negative) and release year and month.
Analyzed popularity by ranking games by total reviews, user score, and average playtime.
Examined seasonal trends by grouping reviews by release month and year and plotting them over time.
Tracked player activity by plotting average and peak monthly player counts for Counter-Strike: Global Offensive.
Compared review sentiment for an individual game (Stardew Valley) using positive versus negative review counts.
Ran an Elden Ring case study covering global achievement completion rates, boss health points, and the number of bosses per region.

Key Findings

Replace these placeholders with your real results from the notebook.

Most popular games: [Top 3 games by total reviews and approximate review counts]
Seasonal pattern: [Which months show the highest review activity, and any trend across years]
Player activity: [How Counter-Strike: Global Offensive average and peak players changed over time]
Elden Ring: [Most and least commonly earned achievements, the boss with the highest health points, and the region with the most bosses]
