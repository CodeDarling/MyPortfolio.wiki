# Exercise 1: One-day weather forecast

![Picture of XML file ](https://github.com/CodeDarling/MyPortfolio/blob/6e033daf255841b02f5c33d8775b055325458089/Create%20XML%20file%20-%201%20day%20weather%20forecast%20screenshot.png)

# Exercise 1: Documentation

| Element | ind. Element | Description | Type | Notes |
| ------- | - |----------- | ---- | ----- |
| dailyForecast | - |top-level | daily forecast data | - | 
| - | date | Date of the day | String | Format: YYYY-MM-DD |
| - | description | The weather forecast | String | Description can have these values: "sunny", "overcast", "partly cloudy", "raining" or "snowing" 
| - | maxTemp | The highest temperature | Number | In degrees Celcius |
| - | minTemp | The lowest temperature| Number| In degrees Celcius |
| - |windSpeed | The wind speed | Number| In kilometers per hour |
| - | danger | true if the weather conditions are dangerous, false if otherwise| Boolean| ---|


# Exercise: TV Program recording

< recordTV >
\
< when date="2015-06-01" time="18:00" format="24"/ >
\
< duration hours="1.5"/ >
\
< station channel="54"/ >
\
< /recordTV >

# Documentation 2

| Element | Element | Element | Description | Type | Required | Notes |
| --------| ------- | ------- |-------------|------|--------- | ----- |
|recordTV | --------|---------| Top-level   | TV & program data | Required | ----|


