## Commandos

En esta sección se busca detallar como funcionan los comandos que se intercambian entre la interfaz y el hardware del EDU LPC. Se va a desarrollar el protocolo que se establece entre ambos dispositivos y los comandos disponibles que pueden darse.


### Formato de comunicación

<div align="center">

| 1er byte | 2do byte | 2do-3er byte | n-simo byte |
| -------- | -------- | ------------ | ----------- |
| _size_ | _command_ | _data_ | _checksum_ |

</div>

Cada transmisión tiene una estructura similar a la de arriba:

- **size**: indica cuantos bytes tiene este paquete de datos sin incluir el byte de _size_.
- **command**: indica la acción que debe tomar el EDU LPC o la interfaz.
- **data**: depende del comando, puede o no estar este byte. Proporciona información adicional necesaria para ejecutar el comando.
- **checksum**: byte de verificación de error. La forma de calcular el checksum puede verse [aquí](https://www.digi.com/resources/documentation/Digidocs/90002002/Tasks/t_calculate_checksum.htm?TocPath=API%20Operation%7CAPI%20frame%20format%7C_____1).


### Lista de comandos

Hasta la fecha, se tienen los siguientes comandos disponibles:

<div align="center">

| Comando | Código | Bytes de datos | Descripción |
| ------- | ------ | -------------- | ----------- |
| _config_ | _0x01_ | _pin_ y _funcion_ | Configura uno de los GPIO disponibles como: _INPUT_, _OUTPUT_, _ADC_ o _DAC_ dependiendo de la disponibilidad del pin. |
| _gpio set_ | _0x02_ | _pin_ | Hace un set en un GPIO previamente configurado como _OUTPUT_ |
| _gpio clear_ | _0x03_ | _pin_ | Hace un clear en un GPIO previamente configurado como _OUTPUT_ |
| _gpio toggle_ | _0x04_ | _pin_ | Hace un toggle en un GPIO previamente configurado como _OUTPUT_ |
| _gpio status_ | _0x05_ | _pin_ | Obtiene el estado de un GPIO previamente configurado como _INPUT_ o _OUTPUT_ |
| _adc read_ | _0x06_ | _channel_ | Obtiene el valor de 12 bits de un GPIO configurado previamente como _ADC_ |
| _lm35 celsius_ | _0x07_ | _None_ | Obtiene el valor de temperatura sensado por el LM35 en grados celsius |
| _lm35 fahrenheit_ | _0x08_ | _None_ | Obtiene el valor de temperatura sensado por el LM35 en grados Fahrenheit |

</div>