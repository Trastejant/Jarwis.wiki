# Jarwis Garden Guardian

Esta placa esta pensada para monitorizar macetas, jardines o cosechas. 

Cuenta con:

* Sensor de humedad ambiental (DHT12)
* Sensor de temperatura (DHT12)
* Sensor de humedad en la tierra
* Sensor de luz

Los sensores analogicos son leidos por un ATtiny85 que además puede transimirlos por 433Mhz. La comunicación con el ESP8266 que envia los datos a Jarwis se realiza por I2C 

## ATtiny

    _____
Rst-|   |-Vcc   0 -> SDA                                                                                                                           
A3 -|   |-2     1 -> MÓDULO 433 Mhz                                                                                                                A2 -|   |-1     2 -> SCL                                                                                                                           GND-|___|-0     A2 -> LDR                                                                                                                          
                A3 -> SENSOR DE HUMEDAD DEL TERRENO 
