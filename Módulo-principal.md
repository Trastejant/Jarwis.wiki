# Modulo principal de Jarwis

## Indice 

1. Descripción
2. Funcionalidades
3. Esquemático
4. Montaje
   4.1. Cara Frontal
   4.2. Cara Trasera

## Descripción

El módulo principal de Jarwis cuenta con sensores y actuadores que permiten monitorizar distintos parámetros del ambiente y en consecuencia realizar algunas acciones, cómo encender elementos alimentados a 5V, activar una luz que permita ver cuando la luz ambiental no lo permita, mostrar información en su pantalla, o activar alertas acústicas en determinadas situaciones. 

Estos módulos se conectar a la unidad de control de Jarwis mediante el uso de WiFi y de la misma forma son fácilmente configurables para unirse a una red Jarwis pre-existente. 


## Funcionalidades

* Comunicación WiFi
* Sensor de humedad y temperatura
* Sensor de luminosidad ambiental
* Luz
* Zumbador para emitir sonidos (alarmas, por ejemplo)
* Función de interruptor remoto para elementos alimentados a 5V
* Pantalla Oled
* Botonera para navegar entre los distintos menús
* Cargador de batería LiPo
* Monitorización del estado de la LiPo
* Posibilidad de alimentarse por USB o desde una batería LiPo de 1s

## Esquematico

## Montaje

La PCB tiene componentes por ambas caras, en la cara frontal se ubican los elementos de interfaz humana (botones, display y zumbador) así cómo el sensor de luminosidad, la cabecera de programación, la cabecera de conexión con la LiPo y el USB para alimentar elementos externos y el de alimentación propia del módulo.

### Cara frontal
![Cara Frontal](https://github.com/crakernano/Jarwis/blob/master/Modulos/jarwis/jarwis_front.png)
----------------------------------------------------
|Componente |  Part  |  Ref  | Valor   | Footprint |
|-----------|--------|-------|---------|-----------|
|Condensador|	C    |	C104 | 	1uF    |   0805    |
|Resistor   |	R    |	R118 | 	220R   |   0805    |
|Resistor   |	R    |	R120 |  1K     |   0805    |
|Resistor   |   R    |  R119 |  100R   |   0805    | 
|Resistor   |   R    |  R122 |  10K    |   0805    | 
|Resistor   |   R    |  R124 |  10K    |   0805    | 
|Resistor   |   R    |  R125 |  10K    |   0805    | 
|Resistor   |   R    |  R123 |  10K    |   0805    | 
|Resistor   |   R    |  R103 |  10K    |   0805    | 
|Resistor   |   R    |  R114 |  10K    |   0805    | 
|Resistor   |   R    |  R116 |  10K    |   0805    | 
|Resistor   |   R    |  R115 |  4.7K   |   0805    | 
|Resistor   |   R    |  R117 |  4.7K   |   0805    | 
|Resistor   |   R    |  R101 |  10K    |   0805    | 
|Resistor   |   R    |  R102 |  10K    |   0805    | 
|Resistor   |   R    |  R108 |   -     |   0805    | 
|Capacitor  |   C    |  C106 |   -     |   0805    | 
|Capacitor  |   C    |  C104 |  1uF    |   0805    | 
|LED        |   D    |  D109 | Status  |   0805    | 
|LED        |   D    |  D102 | Status  |   0805    | 
|LED        |   D    |  D108 | Power   |   0805    | 
|button	    |  SW    | SW101 |         |SW_Push	SW_SPST_B3S-1000|
|button	    |  SW    | SW102 |         |SW_Push	SW_SPST_B3S-1000|
|button	    |  SW    | SW103 |         |SW_Push	SW_SPST_B3S-1000|
|connector  |   J    |J104   |PROGRAM  |PinHeader_1x03_P2.54mm_Vertical|
|connector  |   J    |J102   |LiPo     |PinHeader_1x02_P2.54mm_Vertical|
|display    |oled_display|U102|oled_display|oled_display_0.96|
|USB Type A |connector|	USB_A|	J103|	USB_A|	USB_Micro-B_Wuerth_629105150521_CircularHoles|
|light dependent resistor|LDR03|R1|LDR03|R_LDR_7x6mm_P5.1mm_Vertical|
|speaker    |Speaker|LS101|Speaker|MagneticBuzzer_Kingstate_KCG0601|
|Terminarl Block|Screw_Terminal_01x02|	J1|	Screw_Terminal_01x02	|TerminalBlock_bornier-2_P5.08mm|
|USB Type A connector|	USB_A|	J101|	USB_A|	FCI_87520-0010BLF|


### Cara trasera
![Cara Trasera](https://github.com/crakernano/Jarwis/blob/master/Modulos/jarwis/jarwis_back.png)

----------------------------------------------------
|Componente |  Part  |  Ref  | Valor   | Footprint |
|-----------|--------|-------|---------|-----------|
|Sensor de humedad y temperatura |DHT12|U106|DHT12|DHT12|
|ESP8266 ESP-12E |ESP-12E|	U107|	ESP-12E|
|RGB LED with integrated controller|WS2812B|D106||WS2812B|LED_WS2812B_PLCC4_5.0x5.0mm_P3.2mm|
|RGB LED with integrated controller|WS2812B|D107||WS2812B|LED_WS2812B_PLCC4_5.0x5.0mm_P3.2mm|
|Resistor|R|R121|1K|0805|
|Resistor|R|R3|1K|0805|
|Resistor|R|R2|500Ohm|0805|
|Resistor|R|R111|--|0805|
|Resistor|R|R104|--|0805|
|Resistor|R|R112|--|0805|
|Resistor|R|R107|--|0805|
|Resistor|R|R106|--|0805|
|Resistor|R|R113|--|0805|
|Capacitor|C|C107|--|0805|
|Capacitor|C|C101|--|0805|
|Capacitor|C|C102|--|0805|
|Capacitor|C|C103|--|0805|
|Diode Schottky|D|D104|--|0805|
|Diode |1N47xxA|D1|1N4733AW-TP|0805|
|Didoe|D|D101|--|0805|
|Transistor P-MOSFET |Q_PMOS_DGS|Q103|ZXMP6A13FTA|SOT-23_Handsoldering|
|NPN Transistor|BC850W|Q101|BC850W|SOT-323_SC-70|
|N-channel MOSFET|MMBF170|Q102|MMBF170|SOT-23|
|Linear Regulator, 3.3V|LM1117-3.3|U101|LM1117-3.3|SOT-223-3|
|Li-Po charge |	MCP73831-2-OT|	U103|MCP73831-2-OT|SOT-23-5|
|battery capacity monitoring|TSSOP-8|DS2745U|U1|DS2745U	TSSOP-8_3x3mm_P0.65mm|
|Push button switch|SW_Push|SW104|PROG|	SW_Tactile_SPST_Angled_PTS645Vx31-2LFS|
|Push button switch|SW_Push|SW105|RESET|SW_Tactile_SPST_Angled_PTS645Vx31-2LFS|


_Nota: El jumper JP101 permite el modo de bajo consumo si se cierra mediante una soldadura._

