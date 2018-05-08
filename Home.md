## Methods:
### Forecasting Methods:
All of the forecasting methods take integer day (0 = today, 1 = tomorrow, etc.) and string location ("Seattle, Washington) as arguments. Integer day has to equal the number of days into the future that you want to forecast.
####  condition(day,location):
Returns condition text for the given day and location. Possible return: ("stormy").

####  high(day,location):
Returns an integer representing the high for a given day and location in imperial units. Possible return: (10).

####  low(day,location):
Returns an integer representing the low for a given day and location in imperial units. Possible return: (70).

### Wind Methods:
All of the wind methods take a string location as an argument (ex: "Seattle, Washington).
####  windspeed(location):
Returns an integer representing the windspeed for a given location in imperial units. Possible return: (30).
