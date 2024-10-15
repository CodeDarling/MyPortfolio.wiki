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


# Exercise 2: TV Program recording

![XML file - tv recording](https://github.com/CodeDarling/MyPortfolio/blob/9519405cbcddf938842be45a5c940971591194cc/XML%20file%20-%20record%20TV%20content.png)

# Exercise 2: Documentation

| Element |  |  | Description | Type | Required | Notes |
| --------| ------- | ------- |-------------|------|--------- | ----- |
|recordTV |  |  | Top-level   | TV & program data | Required | - |
|  | when | - | The day and time of the recording | Date and time data | Required | - |
|  |  | date | The date | String | Optional | Format: YYYY-MM-DD. Default is today's date |
|  |  | time | Time the program begins | String | Required | Format: HH:MM with AM or PM afterwards for hour format |
|  |  | format | Format of time - either 12 or 24 | Number | Required | Valid values: 12 or 24 |
|  | duration | - | Lenght of the TV program | Number data | Required | |
|  |  | hours | Number of hours | Number | Required | |
|  | station | - | - | Station data| Required | |
|  |  | channel | The channel to record the content from | Number | Required | |

# Exercise 3: Temperature and humidity (seperate XML tables)

![XML file example - seperate tables](https://github.com/CodeDarling/MyPortfolio/blob/38319e1b2373464e679e44610bf2d066d367f035/XML%20file%20-%20seperate%20tables.png)

# Exercise 3: Documentation

**Top Level**
| Element | Description | Type |
|---------|-------------|------|
| dailyData | Temperature and humidity for one day | [dailyData](#dailyData) element |

***

**< dailyData ><a id="dailyData"></a> : Represents humidity for one day**
| Element | Description | Type | Notes |
| --------| ------------| -----| ------|
| date | The day the temperature is taken | String | Format: YYYY-MM-DD |
| hourlyData | Temperature and humidity for 1 hour | [hourlyData](#hourlyData) element | |

***

**< hourlyData ><a id="hourlyData"></a> : Represents temperature for the current hour**
| Element | Description | Type | Notes |
|---------|-------------|------|-------|
| time | the hourly time-data | String | Format: HH:MM |
| Device | One or more objects with data from each device | [device](#device)-element | |

***

**< device ><a id="device"></a> : Contains temperature and humidity data from any device** 
| Element | Description | Type | Notes | 
| --------|-------------|------|-------|
| id | The device ID | Number | |
| temperature | The measured temperature in Fahrenheit | Number | |
| humidity | The measured temperature in humidity % | Number | |