# Jarwis Garden Guardian

Esta placa esta pensada para monitorizar macetas, jardines o cosechas. 

Cuenta con:

* Sensor de humedad ambiental (DHT12)
* Sensor de temperatura (DHT12)
* Sensor de humedad en la tierra
* Sensor de luz

Los sensores analogicos son leidos por un ATtiny85 que además puede transimirlos por 433Mhz. La comunicación con el ESP8266 que envia los datos a Jarwis se realiza por I2C 

## Indice

* [Attiny85](https://github.com/Trastejant/Jarwis/wiki/Jarwis-Garden-Guardian/_edit#attiny)
* [ESP8266](https://github.com/Trastejant/Jarwis/wiki/Jarwis-Garden-Guardian/_edit#esp8266)
* [Ciclo de vida del módulo](https://github.com/Trastejant/Jarwis/wiki/Jarwis-Garden-Guardian/_edit#ciclo-de-vida-del-m%C3%B3dulo)
* [BOM](https://github.com/Trastejant/Jarwis/wiki/Jarwis-Garden-Guardian/_edit#bom)


## ATtiny

### Pinout

0 -> SDA       
                                                                                                                    
1 -> MÓDULO 433 Mhz

2 -> SCL
                                                                                                                               A2 -> LDR   
                                                                                                                       
A3 -> SENSOR DE HUMEDAD DEL TERRENO 

## ESP8266

Se ha utilizado un ESP-01 por su pequeño tamaño y reducido precio. Este módulo puede comunicarse con el resto de elementos de la placa por I2C pudiendo realizar lecturas directas de temperatura y humedad ambiental. Dado que el ESP-01 carece de pines para realizar lecturas analogicas utiliza el Attiny85 como AC.

Para reducir el consumo energetico el ESP8266 puede cortar la alimentación del resto de los elementos de la placa o encenderlos mediante un transistor. 

### Pinout

2 -> SDA
3 -> SCL
4 -> Activador del Transistor que activa el resto de los elementos de la placa
5 -> Led de estdo

## Ciclo de vida del módulo

1. El ESP-01 sale del modo de sueño profundo. Intenta conectarse a la red WiFi y si establece conexión despierta al resto de elementos de la placa. En caso contrario vuelve a dormir. 

2. Tras una pausa para que todos los elementos arranquen interroga al sensor de temperatura y humedad DHT-12

3. Interroga al Attiny sobre las lecturas de luminosidad y humedad de la tierra

4. Envia los datos a Jarwis via WiFi. 

5. Apaga los elementos de la placa.

6. Vuelve al modo de sueño profundo

### Ciclo de vida alternativo

El Attiny tiene un contador de tiempo. Si pasado cierto tiempo no ha sido apagado interpreta que el ESP-01 no está funcionando y comienza el siguiente ciclo de vida: 

1. Despierta del modo de bajo consumo
2. Toma lecturas de luminosidad y humedad de la tierra
3. Interroga al sensor de temperatura y humedad via i2c
4. Envia la información a Jarwis via 433Mhz
5 Vuelve al modo de sueño profundo 

## BOM




###
