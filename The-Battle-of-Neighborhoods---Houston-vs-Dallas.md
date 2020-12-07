# Coursera_Capstone

# Applied Data Science Capstone Project - The Battle of Neighborhoods

Houston vs Dallas

# 1.0 Introduction

## 1.1 Discussion of the Background

When making plans to travel or move; our bestfriend is usually Google. We type the intended destination into our search bar and might even add top 10 for good measure. The info given to us is not necessarily useful at first glance. Especially, if you intend on traveling to Texas or any other state in the United States. The country is huge and filled with many great places to go. Texas is home to some of the biggest cities in America and it can be daunting on which city to choose, if you were to only able to go to one that is. A city in Texas is just a city in Texas, right? I decided to take a look at both Houston and Dallas. 

## 1.2 Business Problem
The objective was two compare two of the biggest cities in Texas, Houston and Dallas. This involved doing a city-city comparison using venue data collected from Foursquare location API. We will be able to assess the city a bit more granular than just an overall '_top 10 "city name" Google Search_' will give to the average user. Instead, we can begin to understand how citizens experience the city and what to expect from certain neighborhoods. Practical questions can start to be asked and answered with a simple comparison. Doing this city to city comparison allows for any interested parties to muddle over not only on what city but also on what neighborhood to open their wallet and time to.

## 1.3 Target Audience
 * Tourists
 * City Planners
 * New Residents
 * New Business Owners

The most obvious target would be potential tourist. They can really begin to explore the city without even putting 'feet on ground'. Foreign and Domestic tourism is what keeps American cities afloat; a city planner and their team from either Dallas or Houston should be highly interested in how their neighborhoods are unfolding. Any new resident can find out where they would like to move to. They can pin point an exact neighborhood based on the top amenities in the area. Does it have too much or too little of what they are looking for! Similarly, a potential new business owner or venture capitalist is looking for the right neighborhood to put their new franchise. 

# 2.0 Description of Data

## 2.1 Data Collection and Cleaning

To begin the comparison,  I extracted information from multiple places online. The preliminary data needed and used was:

 * Neighborhoods

 * Latitudes

 * Longitudes

Sources of data:

[Houston Wiki](https://en.wikipedia.org/wiki/List_of_Houston_neighborhoods) - **Houston's Neighborhood List**

[Dallas Wiki](https://en.wikipedia.org/wiki/List_of_neighborhoods_in_Dallas) - **Dallas' Neighborhood List**



This information for both the cities will be extracted from their respective Wikipedia pages. If there is no coordinates (as some wiki list do not), I will create a CSV file from the list obtained and use a Geocode program to extrapolate the coordinates. This will go into the CSV file and uploaded to both Kaggle and GitHub. This will be done in order to save on coding real estate and and the amount of request needed just to get coordinates. It will also make replication of the information easier and allows for others to use the information for their own projects in the future.



Also, I will take advantage of using Foursquare' free location API and obtain the venue list for the respective cities. The neighborhoods will be categorized by top 10 venues and then a k-means clustering algorithm will be done in order to start visualizing the data collected. 

