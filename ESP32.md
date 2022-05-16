El dispositivo ESP32 es un microcontrolador con un módulo Bluetooth que permite la comunicación entre dos dispositivos con este protocolo. El IDE para este ejemplo es el de Arduino. Antes de comenzar el proyecto, se debe de instalar esta librería
![fig1](https://user-images.githubusercontent.com/49214324/168694345-e01124d7-9c70-447d-98df-9f32108f6f67.png)

Los elementos principales son los que se describen a continuación:
### Encabezado

```C
#include "BluetoothSerial.h"
BluetoothSerial SerialBT;
```
Se llama a la librería Bluetooth dentro del IDE de Arduino para el manejo de las cadenas de datos
La segunda línea permite usar lo elementos de la librería BluetoothSerial con el acrónimo SerialBT.

###Inicialización

```C
void setup() {
Serial.begin(115200);
SerialBT.begin("ESP32pumitas"); //Bluetooth device name
Serial.println("The device started, now you can pair it with bluetooth!");  
}
```

Se define la velocidad del puerto serial para fines de debugeo. Se define el nombre que se le va a asignar al dispositivo, para que al momento de buscarlo con un teléfono con Android, despliegue este nombre o etiqueta. Se envía un mensaje a través de UART para mostrar que la inicialización a terminado correctamente.

###Bucle

```C
void loop() {

if (SerialBT.available()) {
    
    char incomingChar1 = SerialBT.read();
    
    if (incomingChar1!= '\n'){
      message1 += String(incomingChar1);
      
    }
    else{
      men=true;
      
    }
  }
  if (men){
    Serial.println(message1);
    if (message1 == "adios"){
      SerialBT.println(mess);
    }
    men = false;
    message1="";
  }
}
```

La primer condicional if es verdadera cuando el dispositivo recibe datos por el BTSerial. Los datos son recibidos uno a uno como caracteres, por lo que se van almacenando en una cadena. La cadena se cierra al recibir el salto de línea "\n". Sí ya no se está recibiendo mensaje por BTSerial, quiere decir que se termino de enviar el mensaje y por lo tanto se pone en verdadero la bandera de mensaje recibido (men = true).
El segundo condicional espera a que la bandera de mensaje (men) sea verdadera para escribir por UART la cadena recibida por BTSerial (message1). Sí el mensaje enviado por BTSerial es "adios" se envía el contenido de la variable mess por UART