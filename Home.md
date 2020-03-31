# Capstone Project - The Battle of the Neighborhoods
## Introduction: Business Problem
In this project I will try to find an optimal location for opening a restaurant in New Delhi.

In here I will try to detect locations that are not already crowded with restaurants. In order to give maximum benefit to the stakeholder opening a restaurant It would be preferable to have locations as close to city center as possible.

Data science will be used to find a few most promising neighborhoods in the New Delhi area.

## Data¶
Based on definition of our problem, factors that will influence our decission are:

number of existing restaurants in the neighborhood (any type of restaurant)
Following data sources will be needed to extract/generate the required information:

Centers of candidate areas will be generated using web scraping this website -[https://www.latlong.net/category/districts-102-16.html](https://www.latlong.net/category/districts-102-16.html). After Web surfing I was able to land on this website where the Data for districts of New Delhi is available but unfortunately it has to be scraped and converted into ready to use dataframe
Number of restaurants and their type and location in every neighborhood will be obtained using Foursquare API
![Data](https://github.com/kd-whitehat/Coursera-Capstone/blob/master/1.jpg)
## DATA Cleaning
Data frame has been created but the data consists of many non required districts of India which are not in the current focus of this project
Hence on dropping the non essential district we get ready to use data
![Data](https://github.com/kd-whitehat/Coursera-Capstone/blob/master/2.jpg)
## METHODOLOGY
Data for the districts is set and now is the time getting the information for restaurants in the vicinity of this districts
For getting this information we will use the Foursquare API
We will get the numbers of the restaurant in an area and limit the radius for each area so as to get a figure to work on for each area
### EXTRACTION OF THE DATA WAS DONE USING FOUR SQUARE API
* We extracted the total restaurant for each district and summed it up as a number
* Numbers for each district was added into a new column in the existing dataframe
* The lowest number of restaurant in a district will suggest it as a most suitable location for opening the restaurant
* The Data so extracted and added to the existing data frame is as follows
![Data](https://github.com/kd-whitehat/Coursera-Capstone/blob/master/3.jpg)
### Plot a Bar Chart to get and idea of no of Restaurant in a District
It is quite evident from the Bar Chart below that the most numbers of the restaurant are available in the Green Park, Delhi Area, Aerocity and in Lajpat Nagar Area
![Data](https://github.com/kd-whitehat/Coursera-Capstone/blob/master/4.jpg)
## RESULT
From the above analysis it is evident that the best location to open the restaurant in Delhi is Bindapur New Delhi Area followed by Dilshad Garden.

## CONCLUSION
The above analysis can be vastly improved with an addition of -

* population data of the districts
* Crime Rate data of a district
* Real Estate cost of an area
* Per Capita Income of people living in an area etc.
The type of restaurants can also be decided as per the ratings of the already existing restaurants in an area.