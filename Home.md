# WeatherForecastDisplayer Project Wiki

### Weather forecast for 7 days and current (local) weather data displayer using the [Arduino Opla IoT Kit](https://opla.arduino.cc/).

* Code Repository (GitHub): https://github.com/alexandru-cohal/WeatherForecastDisplayer
* Documentation (GitHub Wiki): https://github.com/alexandru-cohal/WeatherForecastDisplayer/wiki
* Issues tracking (Trello): https://trello.com/b/C7TKDzqB/weather-forecast-displayer

### Detailed Description:
* The _Opla_ unit running this project can run completely wireless, needing only a _WiFi_ connection and a battery as power source.
* Weather forecast for 7 days (including the current day) is obtained from http://www.7timer.info (documentation available here: http://www.7timer.info/doc.php). By using _GET_ request and the provided _API_, the weather forecast data is obtained in _JSON_ format and then parsed.
* The weather forecast contains for each day: minimum and maximum temperature, the weather type (e.g. clear, cloudy, partial rain, light snow) and the wind type (e.g. calm, light, moderate).
* Together with the weather forecast, the date (i.e. day and month) and the week day are also displayed.
* The weather forecast and its date are displayed on a blue background.
* The current (local) weather data contains: temperature, humidity and pressure.
* The current (local) weather data is obtained from the temperature, humidity and pressure sensors available on the _Opla_ unit (_MKR IoT Carrier_).
* The current (local) weather data is displayed on a green background.
* For obtaining the weather forecast data, the _Opla_ unit has to be connected permanently to a _WiFi_ network.
* The credentials for the _WiFi_ network (i.e. SSID and password) are stored in the _arduino_secrets.h_ file.
* The _WiFi_ module is set to work in low power mode.
* The _Opla_ unit can work powered from a battery or through the USB cable.
* The _Touch Buttons_ _0_ (left), _2_ (center) and _4_ (right) are used for switching the displayed weather foreast to the previous or next day or to the current weather (see more information in the next section).
* After _10 seconds_ of inactivity (i.e. no buttons pressed), the weather forecast for the current day will be shown again on the screen (if not already displayed).
* Every _60 minutes_ the weather data will be updated by making a new GET request, receiving the response and reading the sensors' data.

### How To Use:
* Clone the repository
* Add in the _arduino_secrets.h_ file the credentials (i.e. SSID and password) of your WiFi network
* Upload the code to your _Opla_ unit (i.e. _Arduino MKR WiFi 1010_)
* Wait for a couple of seconds for the connection to the WiFi network to be established
* If the connection was successful, the message "Updating the Weather Data" will be displayed on the _Opla_ unit's screen. Otherwise, the screen will remain black
* After the updating is done, the weather forecast for the current day is shown on the display
* By pressing on the _Touch Button 0_ (i.e. the leftmost one) the weather forecast for the previous day (if possible) will be displayed
* By pressing on the _Touch Button 4_ (i.e. the rightmost one) the weather forecast for the next day (if possible) will be displayed
* By pressing on the _Touch Button 2_ (i.e. the central one) the current (local) weather data will be displayed
* After _10 seconds_ of inactivity, the weather forecast for the current day will be shown again (if not already displayed).

### Project Files:
* _wfdOplaNode.ino_: The main file of the project. Contains the _setup_ function (which initializes the _Serial_ port, the _WiFi_ module and the MKRIoTCarrier) and the _loop_ functions (in which the periodic update of the weather data is triggered and the status of the buttons is read and some actions are triggered accordingly).
* _arduino_secrets.h_: The file which contains the _WiFi_ network credentials (i.e. SSID and password)
* _weatherData.h_: The file which contains the declarations of the functions used for getting, processing and displaying the weather data forecast and the current weather data.
* _weatherData.cpp_: The file which contains the definitions of the functions used for getting, processing and displaying the weather data forecast and the current weather data.

### Future Improvements:
* The _WiFi_ module is set to work in low power mode but for saving even more power, after a specific time (e.g. _10 minutes_) the display can be switched off and only when a touch button is pressed, it will be switched on again. I didn't implement this feature because I would like to see all the time the weather forecast for the current day, without needing to press any button.
* Some other energy saving optimizations and settings could be found and implemented.