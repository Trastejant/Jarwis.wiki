# Modulo principal de Jarwis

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