# froggit_server
 Server to receive data from froggit weather stations. The data is optionally relaid via MQTT & APRS and can be saved to a MYSQL database. Multiple stations can be supported in parallel by one server.
# Configuration
Rename "EXAMPLE.env" to ".env" and enter settings that fit your system.
"FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF" represents the PASSKEY of your weather station and is unique to your device.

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

The MQTT topic will be: MQTT_TOPIC_from_.env/PASSKEY/wx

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

## Example APRS raw messages over MQTT

    {
    "station":"OE3TEC-15",
    "wx":"@095035h4830.60N/01604.02E_226/003g017t083r000L715P000h41b10288",
    "parm":":OE3TEC-15:PARM.Rweek,Rmonth,Ryear,Rrate,dewp,UV>10,UV>7,U>5,U>2,U>0,BL",
    "unit":":OE3TEC-15:UNIT.mm,mm,mm,mm/h,C,OK,OK,OK,OK,OK,YY",
    "eqns":":OE3TEC-15:EQNS.0,1.57,0,0,1.57,0,0,7.84,0,0,1,0,0,1,-127",
    "tele":"T#296,0,21,14,0,141,001000",
    "status":">Github: froggit_server, Froggit HP2000"
    }

APRS messages sent vie TCP IP to the APRS network are also sent over MQTT as raw packet data. This can be used to feed a packet radio modem.
The MQTT topic will be: MQTT_TOPIC_from_.env/PASSKEY/aprs
