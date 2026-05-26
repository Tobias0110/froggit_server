# froggit_server
 Server to receive data from froggit weather stations. The data is optionally relaid via MQTT and can be saved to a MYSQL database. Multiple stations can be supported in parallel by one server.
# Configuration
Rename "EXAMPLE.env" to ".env" and enter settings that fit your system.

    DEBUG=false
    # Enable to convert data to usefull units
    TO_NON_RETARD=true
    PORT=7070
    MQTT_ENABLE=true
    MQTT_HOST=mqtt://192.168.1.1
    MQTT_CLIENT=wetterstationen
    MQTT_USER=niceUser
    MQTT_PASSWORD=goodPassword
    MQTT_TOPIC=wetterstation
    MYSQL_ENABLE=true
    MYSQL_HOST=localhost
    MYSQL_USER=niceUser
    MYSQL_PASSWORD=goodPassword
    APRS_HOST=euro.aprs2.net
    APRS_PORT=14580
    # "FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF" is an example for a froggit station key
    # if you don't want aprs: don't input a callsign
    # STATIONS is used to configure the APRS message for one or more weatherstations
    STATIONS='{"FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF":{"mysql":"wetterstation.breitenwaida","call":"N0CALL","ssid":10,"lat":"4780.60N","lon":"01604.02E","comment":"on my shed"}, "EEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEE":{"mysql":"wetterstation.hollabrunn"}}'

# Install

    npm install 'https://github.com/Tobias0110/froggit_server.git'

## Create the database table

    CREATE TABLE breitenwaida (id BIGINT AUTO_INCREMENT PRIMARY KEY, timedate TIMESTAMP, humidityin int, humidity int, winddir int, solarradiation float, uv int, tempin float, baromrel float, baromabs float, temp float, windspeed float, windgust float, maxdailygust float, rainrate float, eventrain float, hourlyrain float, dailyrain float, weeklyrain float, monthlyrain float, yearlyrain float, dewpoint float);

## Config on the weather station

Set the IP address and port for the Ecowitt server to point to the froggit_server instance. The http path doesn't matter.

## Example MQTT message

     {
      "PASSKEY": "FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
      "stationtype": "EasyWeatherPro_V5.1.6",
      "runtime": 10429123,
      "heap": 25680,
      "batt": 0,
      "freq": "868M",
      "model": "HP2000_Pro_V1.9.3",
      "interval": 8,
      "dateutc": "2026-05-23 23:11:31",
      "humidityin": 49,
      "humidity": 88,
      "winddir": 210,
      "solarradiation": 0,
      "uv": 0,
      "tempin": 26.5,
      "baromrel": 1028.65,
      "baromabs": 1002.44,
      "temp": 12.5,
      "windspeed": 0,
      "windgust": 0,
      "maxdailygust": 5.41,
      "rainrate": 0,
      "eventrain": 0,
      "hourlyrain": 0,
      "dailyrain": 0,
      "weeklyrain": 0,
      "monthlyrain": 32.21,
      "yearlyrain": 108.89,
      "dewpoint": 10.6,
      "metric": 1
    }

## APRS raw messages

APRS raw messages are also sent over MQTT. This can be used to feed it directy into a packet radio modem.
