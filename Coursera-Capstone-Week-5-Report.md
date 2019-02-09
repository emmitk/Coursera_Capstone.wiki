### Purpose

This workbook will classify similar suburbs around Australian cities based on the local services and facilities available to residents.

This analysis will allow people to relocate and still maintain their quality of life. 


### Audience

The audience is expected to be anyone in the 25-40 age group. The reason being that group is having the hardest time entering the property market. That is also the group that will most likely have a young enough family that will have the smallest disruption on the dependents lives in the event of a relocation.


### Methodology 

We will perform a KNN classification to use unsupervised machine learning to decide which factors are most influential in deciding clusters.

### Data

Postcodes and Lat/Longs for suburbs in Australia - https://raw.githubusercontent.com/emmitk/Coursera_Capstone/master/Australian-Cities-Top50-ByPopulation-2017.csv

Foursquare places data (Foursquare API) - https://api.foursquare.com/v2/venues/explore

### Results

The results do not show sufficient spread in the 5 clusters. There is a very high incidence of Restaurant and Food related venues which is to be expected as social media sites are predominately focussed on food and food reviews.

The unbalanced clustering show that there the model would need to be tweaked to get a more optimum result. There is possibly not enough data for come these locations (2 locations actually had no data returned from Foursquare so they were dropped). 


### Conclusions

Cluster 1 contains mostly food related businesses. Cluster 4 also has a high number of food venues however there does seem to be more venues related to parks and outdoor activities. We would have expected that most coastal areas would be grouped together, however the Sunshine coast is not grouped with Nelson Bay and Coffs Harbour. This may be due the lack of Foursquare users in different cities around Australia.

To get a better comparison, other attributes can be introduced in to the model to distinguish the cities further. For example, Weather data is readily avialable. Property pricing was going to be included but was not available for these areas for free.