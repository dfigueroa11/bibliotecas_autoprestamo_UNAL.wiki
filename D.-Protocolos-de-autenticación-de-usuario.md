## Protocolos de autenticación de Usuario

Para la autenticación del usuario, se usará como primer elemento el cané que cada estudiante tiene, seguido de un requerimiento a la base de datos, donde se realizará validación por teclado, esta conexión se realizará a través de comunicación serial. 

Actualmente el sistema funciona de esta manera:

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/autenticación.PNG)

para ingresar a cuenta se pude usuario. Sin embargo nuestro sistema pretende como función ofrecer alternativa de lectura de carné. 

### Tarjeta MIFARE

La tarjeta MIFARE es una tarjeta con chip de tecnología RFID 13.56Mhz 1K o 4K Entre las tarjetas RFID, la tarjeta MIFARE ® 13,56Mhz muestra el precio más económico. Pionera en la tecnología RFID en tarjetas de plástico, esta tarjeta MIFARE se usa ampliamente en sistemas de control de acceso, sistemas de transporte y fidelización.  La tarjeta MIFARE es la apuesta segura para administrar el acceso a  instalaciones.[1]

### lector de tarjeta 

El módulo RC522 es Lector-Grabador RFID 13.56MHz, posee comunicación SPI lo que permite trabajar fácilmente con la mayoría de microcontroladores. Utiliza un sistema de modulación y demodulación para todo tipo de dispositivos pasivos RFID de 13.56MHz. El dispositivo maneja el ISO14443-A y soporta el algoritmo de encriptación Quick CRYPTO1 y MIFARE. El rango de detección de tags RFID es de aprox. 5-7cm [2]

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/modulo-rfid-c522.jpg)

-	Voltaje de Operación: 3.3V DC
-	Corriente de Operación: 13-26mA/3.3V DC
-	Corriente de Standby: 10-13mA/3.3V DC
-	Corriente de Sleep: <80uA
-	Corriente pico: <30mA
-	Frecuencia de operación: 13.56 MHz
-	Transferencia de datos: Max. 10Mbit/s
-	Tipos de tarjetas compatibles: Mifare1 S50, S70 Mifare1, MIFARE Ultralight, Mifare Pro, Mifare DESFire.
-	Dimensiones RFID-RC522: 40 mm x 60 mm
-	Dimensiones Tarjeta: 85 mm x 54 mm
-	Temperatura de funcionamiento: -20 a 80 grados centígrados
-	Temperatura de almacenamiento: -40 a 85 grados centígrados
-	Humedad relativa: 5% hasta 95 %
-	La tasa de transmisión por defecto: 9600bps, velocidad de transferencia máxima : 1228800bps

## Opciones de teclado

Para la autenticación Biométrica contamos con dos principales opciones, la primera consiste en la fabricación de un teclado matricial que nos permita tener diferentes configuraciones alfanuméricas para el ingreso de la información requerida por el sistema de la base de datos.

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/keypad.PNG)

Nuestra segunda opción es el uso de un teclado conectado al puerto serial, de tal manera que podamos obtener la información a través de lo que el usiaro digite, como ventaja de esta opción es que se puede aprovechar tecnología ya existente.

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/USB.PNG) [3]

Pruebas: hasta el momento hemos realizado pruebas pero no han sido exitosas por alguno problemas de conexión, pero continuamos realizando avances en el tema, pues se pueden tomar proyectos específicos para esto.

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/reclado_prueba.jpeg)

teclado ps/2

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/teclado_ps_2.PNG)

con este teclado agregamos una prueba de funcionamiento. Con ayuda del osciloscopio, podemos realizar una verificación de transmisión de información, ubicando los cables de datos y de reloj, podemos cerciorarnos del comportamiento del mismo al presionar cada tecla. 

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/teclado_ps_2_prueba.jpg)

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/teclado_ps_2_prueba.PNG)




[1] A3m.eu. 2022. ¿Qué es una tarjeta MIFARE? Fabricación y venta a precios de descuento. [online] Available at: <https://a3m.eu/es/tarjeta-mifare> [Accessed 28 April 2022].

[2]AV Electronics. 2022. Módulo NFC RFID RC522 - AV Electronics. [online] Available at: <https://avelectronics.cc/producto/modulo-rfid-rc522/> [Accessed 28 April 2022].

[3] Youtube.com. 2022. [online] Available at: <https://www.youtube.com/watch?v=0JZHs-BnXFw> [Accessed 28 April 2022].
