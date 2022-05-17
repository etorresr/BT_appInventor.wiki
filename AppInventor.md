# AppInventor
Es una herramienta desarrollada por el MIT para hacer pruebas de concepto y ayudar en la enseñanza de este tipo de hardware a nivel pre-universitario. Para accesar es necesario usar una cuenta de google a traves de la página [appInventor](https://appinventor.mit.edu/)
![fig2](https://user-images.githubusercontent.com/49214324/168699776-b4b710cc-56e2-467b-a4cf-64d21fb73479.png)

Dentro del entorno se selecciona un nuevo proyecto en el que se define el tamaño de pantalla con el que se desea trabajar (por omisión 505x320 pixeles)
![fig3](https://user-images.githubusercontent.com/49214324/168699989-02baf0ae-1b59-41c9-9f74-6fb1267dcc9c.png)

En este primer ejercicio vamos a colocar en orden descendente un elemento a la vez. Como se muestra en la imagen anterior. Cada elemento se localiza en los menus de la izquierda siguientes:
![fig5_4](https://user-images.githubusercontent.com/49214324/168700287-6cc16eef-94c3-4baa-961f-aeb263bc6f23.png)

Una vez terminada la parte gráfica de la interfaz se da click en el botón Blocks, que se encuentra en la parte superior derecha de la página.
![fig6](https://user-images.githubusercontent.com/49214324/168700977-a683fdcc-d9fe-4a7f-82eb-499ad88c053d.png)

La imagen muestra el nuevo entorno para asociar a cada objeto una acción. La imagen muestra con colores el lugar donde puede ser ubicado cada bloque en la sección de la izquierda llamada "Blocks". Siga el diagrama propuesto y al terminar de hacer las uniones de los bloques mostrados, podrá verificar su funcionalidad al hacer click en el menú "Connect" y la opción "AI Companion". (Para ello, debe descargar primero en su teléfono Android la app MIT AI2 Companion)
![fig7](https://user-images.githubusercontent.com/49214324/168701558-d88b1a70-7d4c-4789-9df8-a37d12fe516b.png)
Por último, se debe tener ya descargado el código descrito en la sección ESP32 en su dispositivo y activar el monitor serial a 115200 baudios. primero deberá vincular el dispositivo a través del botón "BT_conectividad", donde mostrará todos los dispositivos Bluetooth vinculados. Seleccione el suyo con el nombre propuesto en su IDE de arduino. Enseguida, podrá presionar el mensaje y se enviará la cadena de caracteres descrita en el siguiente bloque
![fig8](https://user-images.githubusercontent.com/49214324/168702459-a4cf25cd-c434-48f8-a773-b1603f504320.png)

Observe que en un bloque lleva un "\n" que indica al ESP32 que es el final de la cadena a transmitir. En el otro es sólo para que aparezca el mensaje enviado en la aplicación.
