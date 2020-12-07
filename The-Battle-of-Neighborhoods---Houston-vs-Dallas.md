# Coursera_Capstone

## Applied Data Science Capstone Project - The Battle of Neighborhoods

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

## 2.1 Data Sources

To begin the comparison,  I extracted information from multiple places online. The preliminary data needed and used was:

 * Neighborhoods

 * Latitudes

 * Longitudes

Sources of data:

[Houston Wiki](https://en.wikipedia.org/wiki/List_of_Houston_neighborhoods) - **Houston's Neighborhood List**

[Dallas Wiki](https://en.wikipedia.org/wiki/List_of_neighborhoods_in_Dallas) - **Dallas' Neighborhood List**

[Houston Coordinates](https://latitudelongitude.org/us/houston/) - **Latitude and Longitude of Houston**

[Dallas Coordinates](https://latitudelongitude.org/us/dallas/) - **Latitude and Longitude of Dallas**

The Neighborhood Coordinates came in the data **2.2 Preparation and Cleaning** phase. 

Used Foursquare's free location API to obtain the venue list for the respective cities. 

## 2.2 Data Preparation and Cleaning


This information for both the cities was scraped from the respective city's Wikipedia pages shown above. There were no coordinates for either city. I decided to frontload the work and create a CSV file from the list obtained and used Google Sheets to extrapolate the coordinates and clean the list before putting it into a Pandas Data frame. The files can be found both on Kaggle and in this Github's repository under 'Final'. Neighborhoods had new and old names in the list and the final list used excluded the old names. 

 * [Houston Kaggle Dataset](https://www.kaggle.com/mrchristolpher/houston-texas-neighborhoods-lat-long-list)

 * [Houston CSV GitHub](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Data/Houston_Texas_Neighborhoods_Lat_Long_List%20-%20Sheet1.csv)

 * [Dallas Kaggle Dataset](https://www.kaggle.com/mrchristolpher/dallas-texas-neighborhoods-lat-long)

 * [Dallas CSV GitHub](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Data/Dallas_Texas_Neighborhoods_Lat_Long%20-%20Sheet1.csv)

This was done in order to save on coding real estate and decrease the amount of request needed just to get the coordinates. It also makes replication of study easier and allows for others to use the information for their own projects in the future.

Also, I used Foursquare API location data to extract venue based information for each of the neighborhoods. I used the location data to find the top and unique venues in each of the neighborhoods. This venue based information was then utilized to perform a city-to-city comparison based on some of the main neighborhoods to look for similarities or dissimilarities. For efficiency, I only queried the top 5 neighborhoods with the most venues. I used a search radius of 1600m for Houston and 800 for Dallas. The discrepancies in the radius was used as a rough estimation on relative size of neighborhoods based on city size. Houston is just about twice the size of Dallas. This will give more room for error, however I found it a quick and rough solution for problem I didn't have reliable or obtainable information on.

To use the data with Foursquare we only needed the Coordinates and Neighborhoods. So I dropped those:


![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/Houston_DF.JPG)

Table 1a. Houston Data Frame (head)



![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/Dallas_DF.JPG)

Table 1b. Dallas Data Frame (head)
 
 

# 3.0 Exploratory Data Analysis

## 3.1 City Data

 * Houston contained 88 neighborhoods with 4153 total venues. There were 318 unique venues in Houston.

 * Dallas contained 118 neighborhoods with 3020 total venues. There were 264 unique venues in Dallas.

Let's remember that Houston's venue search radius was twice the size of Dallas' and it did not equal to twice the total venues. The quick solution seems to have worked as intended but scraped a few extra venues from the bordering neighborhoods. This can be logically explained as partly useful given that residents in a neighborhood most likely travel to their 'neighbors'. 

## 3.2 Venue Data

Foursquare location data services were used to obtain up to 100 venues for each neighborhood with in the respective radiuses. Looking at 100 venues gave a good estimate of what kind of neighborhood it is. I used this information to look at the most common venues in the most "venue-dense" neighborhoods of Houston and Texas as frequency bar graphs (Figure 1).

![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/Houston_Freq_1.JPG)


![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/Houston_Freq_2.JPG)


![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/Dallas_Freq_1.JPG)


![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/Dallas_Freq_2.JPG)

 * Figure 1 - Houston (1&2) and Dallas(3&4) Venue Frequency - Top 2 Neighborhoods 

We can see that both Houston's and Dallas' 'Downtowns' top venue was a hotel and then match with similar restaurants. However, the main difference seems to be that Dallas has more Coffee based venues while it was missing "Mexican Restaurant" even though this was Houston's number 2 venue.
In order to explore the venue data in more a granular way and further use it for clustering analysis, I arranged the foursquare venue data into pandas data frames (Table 2) did the following:

1. Create a data-frame with pandas and give it dummy variables for each of the venue categories.
1. Get the mean of each venue category using pandas 'groupby' method on the 'Neighborhood' column.
1. Use the "venue category mean" to obtain a data frame for each city giving the ten most common venues for each neighborhood.

![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/dummy_houston10.JPG)

Table 2a. Houston

![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/dummy_dallas10.JPG)

Table 2b. Dallas

This information was then given dummy variables and used for clustering. From a quick glance, we can see that certain neighborhoods are clearly more residential and other commercial and that some neighborhoods do not have the same size (we can see go karts and golf course) just in the first 10 neighborhoods of our data frames.

3.3 K-Means and Clustering

Before final visualization, I performed a 'k-means' algorithm using the most common Euclidean metric in order to find common neighborhoods and begin grouping/clustering them. To find how many clusters to use for Houston and Texas, I attempted to find the 'elbow' for each. Figure 2a/2b will show Houston and Dallas respectively. The elbow method uses the within-Cluster-Sum of Squared Errors (WSS) for different values of k and we can choose the value of k for which WSS becomes first starts to diminish and can be seen as an 'elbow' plots shown below. 


![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/kmeans_h.JPG)

Figure 2a - Houston

![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/kmeans_d.JPG)

Figure 2b - Dallas

We can see that Houston's 'elbow' is at 4 while Dallas is at 6. Although there maybe better methods to find the best k, I made the decision to continue the analysis using these as the change in slope severity seemed obvious enough for both.
 
# 4.0 Discussion of Results

## 4.1 Results

The business problem was to give more granular insight into both cities and their neighborhoods for tourists, city planners, potential new residents and business owners than that of a quick google search of the city. Some key factors to keep in mind before a breakdown of the two cities and neighborhoods would be the overall size difference and the lack of other variables other than venue type and amount. The latter being more hindering to figuring out what exactly is happening in the neighborhoods. We can see from exploratory analysis and the amount of clusters that Dallas is potentially more diverse in than Houston in relation to venue/neighborhood makeup. However, when we look at how the clustering ended up shown in Table 3, Houston seems to be more diverse as its venue/neighborhood makeup is spread more evenly throughout the clusters.

![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/GroupTable.JPG) 

Table 3 - Cluster Totals for Houston and Dallas

Visualizing this in Figure 3 with map comparison it really brings the difference to light.

![](https://github.com/MrChristolpher/Coursera_Capstone/blob/main/Final/Images/Maps.JPG)

Figure 3 - Houston (left) and Dallas (right)

## 4.2 Improvements

 * The main improvement that could be made would be to add variable categories instead of just venues. Population, Cost of Living, etc. It would give a better picture for the cities.

 * Smaller target region for the city, such as just the 'inner city'. This would help out with search radius.

 * Search radius - have a few more depending on the size of the neighborhood. This data seems to be missing or hard to obtain but would make for a more accurate study. 

 * If there are better techniques on finding the best k-value, use it.

# 5.0 Conclusion

An analysis of the city data provided by Wikipedia and its corresponding neighborhood venue data was done on Houston and Dallas. Exploratory and visualization analysis was done on the data gathered. Further clustering analysis (k-means) was performed on the venue data to categorize neighborhoods into similar clusters using the k-means algorithm with the Euclidean metric. With the limited amount of variables used, **the analysis revealed that Houston seems to have more diverse neighborhoods than Dallas even though they have similar venues.**

For any interested party, one would need to do a more complete analysis adding features such as population density, cost of living, crime rate, etc.