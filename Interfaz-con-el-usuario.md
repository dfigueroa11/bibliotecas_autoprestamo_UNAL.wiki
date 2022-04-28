# Comunicación con el sistema de información

Una de las principales características de los sistemas inteligentes es la conexión con los sistemas de información, el usuario de la biblioteca, requiere acceder al sistema central de datos que contiene, el usuario debe acceder a:

- su cuenta en el sistema nacional de bibliotecas.
- validación biométrica.
- estado actual del libro.
- autorización para devolver el libro o para pedirlo prestado si se encuentra disponible.

### Lenguaje Machine to machine: protocolo MQTT

Como regla general la totalidad del sistema inteligente, ha adoptado el protocolo MQTT para la comunicación entre los diferentes dispositivos debido a que "El protocolo MQTT se ha convertido en uno de los principales pilares del IoT por su sencillez y ligereza. Ambos son condicionantes importantes dado que los dispositivos de IoT, a menudo, tienen limitaciones de potencia, consumo, y ancho de banda." [1]

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/MQTT.jpg)

## Pantalla

Este  módulo  consta de una pantalla LCD que nos permitirá desplegar imágenes, programar gráficos, textos, colores.

-	Voltaje de operación: 5 VDC
-	Controlador gráfico (driver): R61505 
-	Controlador de pantalla con buffer de video incluido
-	Interface LCD: Data (8 pines) Control (5 pines)
-	Interface micro SD: SPI (SS,DI,DO,SCK)
-	Nivel lógico de SPI: 3.3 - 5V
-	Tamaño de la pantalla (diagonal): 2.4" (61mm)
-	Resolución: 240x320 píxeles
-	Profundidad de color o bits por pixel: 16/18 bpp
-	Cantidad de colores: 262144 colores (18-bit: R6G6B6)
-	*Puede trabajar opcionalmente a RGB 16-bit: R5G6B5
-	Dimensiones pantalla: 49*38mm (área visible)
-	Dimensiones placa: 72*52mm
-	Socket para memoria externa micro SD
-	Pantalla táctil resistive
-	Fabricante: mcufriend


![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/pantalla.jpg)
![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/pantalla_2.jpeg)

