NodeECU basierter Temperatursensor

# Hardware
1. NodeECU ESP8266 Board
2. DHT22 AM2302 Temperatursensor und Luftfeuchtigkeitssensor 
3. Breadboard für den provisorischen Aufbau
4. Breadboard Kabel
5. USB-Netzteil


# Software
## WLAN-Sensor
### Prerequesits
The Sketch for the sensor is programmed in the Arduino IDE. The following libraries need to be installed in the IDE to programm the NodeECU / the DHT22 sensor:
* Adafruid Unified Sensor
* The "DHT sensor library"
Use the Arduino IDE Library Editor to install these libraries.

To programm the NodeECU ESP8266 the following board must be installed and used from the Board library:
* esp8266


Siehe Software im GIT hier.

## Server
Ggf. MQTT Server Software auf Linux analog hier: [https://www.raspberry-pi-geek.de/ausgaben/rpg/2019/06/wlan-sensor-zum-ueberwachen-von-luftfeuchtigkeit-und-temperatur/](https://www.raspberry-pi-geek.de/ausgaben/rpg/2019/06/wlan-sensor-zum-ueberwachen-von-luftfeuchtigkeit-und-temperatur/)