# Fart-One beacon

## Hardware
### Dev board
ESP8266 based WeMos D1 Mini
### Distance sensor
HC-SR04 5V Ultrasonic Distance Sensor
### Pinout
| D1 Mini | HC-SR04 |
|---------|---------|
| D1 | Trig |
| D2 | Echo |

## config
Config need to be uploaded to ESP8266 filesystem as `config.json`. You can use https://github.com/esp8266/arduino-esp8266fs-plugin for that. Just place `config.json` in `data` directory of your sketch and run Tools > ESP8266 Sketch Data Uploader.

### Sample config.json
    {
	"SSID" : "wifi_SSID",
	"wifiPassword" : "wifi_password",
	"mqttServer" : "mqtt_server",
	"mqttUser" : "mqtt_user",
	"mqttPassword" : "mqtt_password",
	"officeId"	: "office_id"
    }
## message

### JSON Template
Moved [here](Comunication)

### MQTT parameters
* **QOS** - 1
* **retain** - set/true

