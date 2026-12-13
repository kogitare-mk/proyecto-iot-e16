###  Progress and Operation of Project P14 - Scanning Ultrasonic Radar
Project Members: Martin Ferreira, Lukas Fuentes, Lucas Miranda, Martin Caniuñir, Ángel Sepulveda
__________________________________________________________________________________________________________________

| Essential librarys for the source code to function   |
|--------------------------------------------------------|
| ESP32Servo            | Use of the servomotor SG90     |
| Wire                  | LCD - ESP32 Communication      |
| Adafruit_GFX          | LCD Drawing tool               |
| Adafruit_SSD1306      | LCD Controller                 |
| WiFi                  | ESP32 WiFi Communication       |
| PubSubClient          | MQTT Broker Library            |
| ArduinoJson           | Json Payloads Formatter        |

__________________________________________________________________________________________________________________

GT1-Week3: https://wokwi.com/projects/472364804717868033 - Simulated data

| Measured Distance (cm) | Nominal distance (cm) | Real mesurement (cm) | Calibrated measurement (cm) | Filtered (cm) | 
|---------------------|-----------------------|-----------------|-----------------|----------------|
| <11>                  | <11.01>| <13.65>| <13.56>| <13.63>|
| <30>                  | <30.24>| <33.76>| <33.76>| <36.73>|
| <20>                  | <20.05>| <23.05>| <20.04>| <18.64>|

m_CAL: 0.96 ; b_CAL: 2.094 ; Tolerance: 4cm ; N_filtro: 5 The filter delays per 2 measurements, in a mechanical sweep it desplaces angularly the scanned object. 

__________________________________________________________________________________________________________________

Sensor: HC-SR04 | Family: D
Reference: Ruler or measurement tape, two distances are set as a default to calibrate the deviation
Reference validated by: <Reiner>

| Condition                          | Declared measurement |
|------------------------------------|-----------------|
| Module supply                      | 5 V |
| ECHO voltage divisor               | 10 k / 20 k; Measured tension at the middle point: <3.26V> |
| Pins                               | TRIG GPIO 5, ECHO GPIO 18 |
| Room temperature                   | <17°C> (Since sound velocity depends on it) |
| Calculated sound velocity by room temperature      | <341.6m/s> (341,6 at 17 °C) |
| Delay between shots                | <100ms> |
| Sweep arc                          | from 10 to 170 degrees, 10 degree jumps |
| Sensor assembly                    | <Centered and stable on top of the servomotor> |
| Servomotor supply                  | 5V Rail, Common ground|

| Criteria                                        | Accepted tolerance |
|--------------------------------------------------|---------------------|
| Deviation respect to ruler                   | <+/- 3cm> |
| Porcentage of expired measurements accepted       | <10%> |

| Real distance (cm) | Sensor medium (cm) | Dispersion (cm) | Deviation (cm) | Deviation (%) | Expired (%) |
|---------------------|-----------------------|-----------------|-----------------|----------------|---------------|
| <60>                  | <60.006>                    | <0.6>              | <0.0>              | <0.1>             | <0.01>            |
| <30>                  | <30.02>                    | <0.8>              | <0.02>              | <0.6>             | <0.012>            |


| Provocated situation          | Sensor response | Action caused by Firmware |
|--------------------------------|----------------------|----------------------------|
| No obstacle (Lost signal) | < >MAX / 0>  | <If 4 errors are detected in a full sweep, changes to ESTADO_ERROR (Default error case) and moves the servomotor to 90 degrees>                     |
| Object in sensor dead zone    | <Wrong lectures>        | <Filtered by default, or it'll be ignored if the logical limits are exceeded>                         |

The worst case scenario, rounded up, is used instead of the average; One incorrect measuremed angle out of five can cause the polar map to distort, and on a map, an error at a single point is visible

| Parameter                         | Measured value |
|------------------------------------|--------------|
| Angles                 | <10>          |
| Registered laps                | <5>          |
| No echo angles                    | <5%>          |
| Laps dispersion        | <3cm> |
| Worst angle                    | <5> (cm) |
| Whole sweep duration   | <1700ms>         |

Angles without echo concentrate in zones where the ultrasonic pulse impacts on non perpendicular surfaces. 
Team justification: Since the acoustic signal suffers fom specular reflection when bouncing off of inclined surfaces, the sound wave deviates out of the ultrasonic range, provoking a timeout because of losts echos.


| MQTT Broker publication nodes      |
|------------------------------------|
| curso/E16/P14/radar                | (Radar measurement bucket)
| curso/E16/P14/radar/estado         | (Radar state bucket)
| curso/E16/P14/radar/cmd            | (Bucket for the usage of NodeRED commands - QoS 1)


### Data intake and InfluxDB data model (GT5)

The data pipeline operates in three secuences. The ESP32 publishes the JSON payload onto the MQTT Broker. The telegraf agent, subscribed to the course topic, Dinamically extracts the information 
out of the topic levels to generate the tags, and lastly persists on the InfluxDB Data timeline

| Resource on the course Backend | Name |
|----------------------------|--------|
| Organization               | curso-iot |
| Common bucket               | mediciones |
| Common measurement          | mediciones |

| Structural tags (Identity) | Project fields |
|--------------------------------|-----------------------------------------|
| equipo="E16"                   | distancia (cm)                          |
| proyecto="P14"                 | angulo (degrees)                        |
| nodo="radar"                   | bus_ok (1/0)                            |
| topic="curso/E16/P14/radar"    | sensor_ok (1/0)                         |

## GT6: Observability, warnings and remote control

### Grafana warnings justifications.
* **Critical Threshold (30 cm):** Defined on the project charter as a safety limit. The same parameter is used by the local finite state machine to trigger the intrusion state.
* **Noise margin ($40\sigma$):** On GT1 we defined a noise margin of approximately 0,5 cm on standby. With objects at 50 cm away, we have a 20 cm safety margin. This makes it matematically impossible for the noise to trigger a false alarm
* **Confirmation period ( 2 mins «For» ):** Serves as a transitory filter. The radar ignores fleeting objects (Such as someone walking by) and only triggers the alert if the obstacle stays still for 120 seconds
* **Down detection (NoData):** If the ESP32 loses WiFi connection, data transfers stops. If 5 minutes without telemetry passes, the alert will change to the state NoData, visually notifying the node down state.

### Remote commands and security (Node-RED)

The ESP32 keeps an active and non-blocking subscription to the topic `curso/E16/P14/radar/cmd`.

* **Receive `{"cmd": "ON"}`:** Asincronically turns a visual alert through the finite state machine.
* **Receive `{"cmd": "OFF"}`:** Turns off the visual alert immediatly
* **Security (Timeout):**
* To avoid the system stays blocked in a alarm state if the connections is broken, the firmware includes a maximum actualization limit (`T_MAX_MS`) of 60 seconds. After that time without a new command, the alarm automatically turns of for safety reasons.
