# Documentation exercise 1: Weather forecast for one day

{
\
"date": "2015-09-01",
\
"description": "sunny",
\
"maxTemp": 22,
\
"minTemp": 20,
\
"windSpeed": 12,
\
"danger": false
\
}

**This element represents one day's weather forecast data**

| Element | Description | Type | Notes |
| ------- | ----------- | ---- | ----- |
| date    | Date of the forecast| String| Date format: YYYY-MM-DD| 
| description | Text description for the specific weather | String | Description can have these values: "sunny", "overcast", "partly cloudy", "raining" or "snowing" |
| maxTemp | The highest temperature | Number | In degrees Celcius |
| minTemp | The lowest temperature| Number| In degrees Celcius |
| windSpeed | The wind speed | Number| In kilometers per hour |
| danger | true if the weather conditions are dangerous, false if otherwise| Boolean| ---|

# Documentation Exercise 2: Weather forecast for 3 days

{
\
"longitude": 47.60,
\
"latitude": 122.33,
\
"forecasts": [
\
{
\
"date": "2015-09-01",
\
"description": "sunny",
\
"maxTemp": 22,
\
"minTemp": 20,
\
"windSpeed": 12,
\
"danger": false
\
},
\
{
\
"date": "2015-09-02",
\
"description": "overcast",
\
"maxTemp": 21,
\
"minTemp": 17,
\
"windSpeed": 15,
\
"danger": false
\
},
\
{
\
"date": "2015-09-03",
\
"description": "raining",
\
"maxTemp": 20,
\
"minTemp": 18,
\
"windSpeed": 13,
\
"danger": false
\
}
\
]
\
}

**The table below describes the elements in a three-day weather forecast**

| Element      | Indent. Element | Description | Type | Notes |
| -----------| - |----------- | ---- | ----- |
| longitude || Longitude of the location | Number | -|
| latitude | - | Latitude of the location  | Number | - |
| forecast | - | forecast for the specific day | An Array of daily forecast Objects | - |
| | date | Date of the forecast| String| Date format: YYYY-MM-DD| 
| | description | Text description for the specific weather | String | Description can have these values: "sunny", "overcast", "partly cloudy", "raining" or "snowing" |
| | maxTemp | The highest temperature | Number | In degrees Celcius |
| | minTemp | The lowest temperature| Number| In degrees Celcius |
| | windSpeed | The wind speed | Number| In kilometers per hour |
| | danger | True if the weather conditions are dangerous, false if otherwise| Boolean| ---|
