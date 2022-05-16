El dispositivo ESP32 es un microcontrolador con un módulo Bluetooth que permite la comunicación entre dos dispositivos con este protocolo. El IDE para este ejemplo es el de Arduino. Antes de comenzar el proyecto, se debe de instalar esta librería
![fig1](https://user-images.githubusercontent.com/49214324/168694345-e01124d7-9c70-447d-98df-9f32108f6f67.png)

Los elementos principales son los que se describen a continuación:
### Encabezado
```C
#include "BluetoothSerial.h"
BluetoothSerial SerialBT;
```
Se llama a la librería Bluetooth dentro del IDE de Arduino para el manejo de las cadenas de datos