El diseño de los circuitos impresos se llevo a cabo a través del software _KiCad_, el cual es un programa abierto y gratuito que incorpora funcionalidades de creación y visualización de esquemáticos, ruteo de caminos para PCB con configuración de reglas de diseño, e incluso una previsualización 3D del resultado.

# Sección Digital
Para realizar el diseño de la sección digital, fue necesario seguir los lineamientos propuestos en el datasheet del procesador ESP-32, en cuanto a alimentación de pines y conexiones necesarias. El esquema general obtenido se observa en la imagen a continuación, el cual a su vez se presenta en la carpeta [esquematico_ESP32](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/tree/main/esquematico_ESP32):

<p align="center">
<img width="600" alt="esquematicoGrande_page-0001" src="https://user-images.githubusercontent.com/85375999/177207384-b8326680-679d-4a6c-a9aa-2520ab22dee6.jpg">
</p>

Dentro del bloque **ESP32** se nota la adición de un sub bloque llamado **Programador**. Dicho bloque tiene como función el agregar los puntos de conexión para el programador del microprocesador, el cual es conectado a través de los puertos UART (Rx y Tx) del mismo. También se tiene un pequeño apartado para los circuitos de _debouncing_ para los botones y booteo y reseteo. Dentro de este mismo esquema se notan otras dos hojas jerárquicas de importancia, las cuales son _Periféricos_ y _Funcionamiento_. 

## Periféricos
En la sub hoja jerárquica de periféricos, se encuentran las distintas conexiones necesarias para los dispositivos que se comunican directamente con el procesador. EL contenido de la hoja jerárquica es el que se observa a continuación:

<p align="center">
<img width="600" alt="esp32_2-perifericos_page-0001" src="https://user-images.githubusercontent.com/85375999/177212303-4848e7f8-bc6f-4e60-85c5-b27f743dcf78.jpg">
</p>

Se tiene entonces distintos apartados para los distintos dispositivos, los cuales son:
* Lectores RFID
* Pantalla OLED
* Placa de desmagnetización 
* Teclado
* Leds de indicación 
* Conversor de niveles lógicos

Para el caso de los lectores RFID y la pantalla, estos poseen conexión a través del mismo Bus y protocolo SPI. Por lo tanto, dichos dispositivos compartirán las conexiones _MISO_, _MOSI_ y _SCK_; mientras que variarán en su conexión del _Chip Select_ o CS, para conocer cual de estos se está empleando.

El sistema de entrada de texto del sistema consiste en un teclado con conexión PS2, cuyo protocolo requiere únicamente de dos pines de conexión, para los **Datos** enviados y para el **reloj** de sincronización. Debido a la dificultad para agregar un conector tipo PS2 directamente a la PCB, se optó por agregar un conector tipo USB A hembra, el cual servirá de conexión para el teclado mediante un adaptador. Un punto importante a destacar es el de la sección de **Conversor de niveles lógicos**, dado que la tensión de salida del teclado empleado alcanza los 5V. Este es un umbral que no es permitido en los pines GPIO de la ESP32, por lo que es necesario implementar los circuitos que se observan a continuación:

<p align="center">
<img width="350" alt="esp32_2-perifericos-Conversor de niveles_page-0001" src="https://user-images.githubusercontent.com/85375999/177218223-db071214-0370-4215-8b94-f5a20c312693.jpg">
</p>

Estos esquemáticos corresponden a los conversores de niveles lógicos, que permiten recuperar los bits enviados por por el teclado pasando de un nivel alto de 5V a uno de 3.3V que si puede ser leído por los pines GPIO de la ESP32.

## Funcionamiento
El bloque de funcionamiento está dedicado exclusivamente a la sección de alimentación para la ESP32. Como se mencionó en la sección [Alimentación](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/wiki/Alimentaci%C3%B3n) se requieren de dos fuentes de tensión, una de 5V y otra de 3.3V. Por lo tanto se tienen los esquemáticos vistos a continuación:

<p align="center">
<img width="750" alt="esp32_2-funcionamiento_page-0001" src="https://user-images.githubusercontent.com/85375999/177218987-28307004-8914-40cd-bb8e-cb7cfe69ffe8.jpg">
</p>

Entonces, el convertidor DC-DC tipo Buck se encarga de disminuir la tensión de alimentación de 12V a 5V necesario para alimentar el teclado, mientras que el regulador lineal pasa de 5V a 3.3V para alimentar a la ESP32 y los demás periféricos.

# Sección de Potencia 
Las necesidades presentes para la desmagnetización de un libro son las expuestas en la sección [Desmagnetización del Libro](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/wiki/Desmagnetizaci%C3%B3n-del-libro). Teniendo entonces necesidades de altas corrientes y limitaciones de tamaño para la placa de circuito impreso, se optó por realizar un esquemático y placa adicional, que contenga únicamente el circuito de puente H encargado de generar el campo de magnetización/desmagnetización. Por tanto, el circuito general de esta segunda placa es el que se observa a continuación: 

<p align="center">
<img width="600" alt="BookSensitizer_page-0001" src="https://user-images.githubusercontent.com/85375999/177223756-2bbf40e9-bc9c-4aa2-ad49-e8950a512bde.jpg">
</p>

En esta placa se observan dos bloques principales, que corresponden a los controladores _High side-Low side_ para ambos brazos del puente. Estos van conectados a los gate de los MOSFET de potencia IRF630, donde los pares que conforman un brazo del puente se encienden de forma alternada (es decir que si el mosfet flotante está polarizado y encendido, el de abajo estará apagado). La carga del puente se trata de una bobina de tipo Hemholtz de aproximadamente 200 espiras, que al pasar por este una corriente de aproximadamente 8A generaría un campo magnético de 230 gauss.
El esquemático muestra además dos conectores tipo Jack barrel, en donde uno permite energizar directamente la placa de potencia con el adaptador de 12V, mientras que el segundo sirve de función _pass through_, es decir para enviar alimentación directamente a la placa de lógica digital. 

Entrando más en detalle, los controladores de medio puente corresponden a los integrados LM5104, donde cada uno se encarga de polarizar uno de los MOSFET flotantes, mientras que activa y desactiva alternadamente ambos transistores. La configuración necesaria de elementos para el correcto funcionamiento del integrado se encuentra dentro de las hojas jerárquicas llamadas _driver1_ y _driver2_, siendo la misma para ambos. Dicha configuración consta de distintos capacitores de bypass, resistencias y diodos de protección a los gates de los MOSFET, resistencia de tiempo muerto y un capacitor de **bootstrap** para la polarización del transistor flotante. El esquemático se tiene en la siguiente imagen: 


<p align="center">
<img width="750" alt="BookSensitizer-driver1_page-0001" src="https://user-images.githubusercontent.com/85375999/177227249-ff7c130c-552c-40f8-aa8c-5394f7651ccf.jpg">
</p>

# Resultados de PCB 

Al completar los esquemáticos de todos los circuitos necesarios dentro de ambas placas, se procedió entonces con el diseño propio de las PCB. Para esto se emplearon las condiciones de fabricación provistas por _JLCPCB_, en donde el límite inferior de tamaño de las pistas es de 0.27mm, así como un límite de 0.2mm para el agujero de los elementos truehole. Por la cantidad de elementos en las placas, se emplearon un total de 2 capas de cobre, siendo las inferiores únicamente para conexión. Además cabe resaltar que en la placa de potencia, debido a las altas corrientes, se opta por no utilizar pistas para conectar los componentes de potencia, sino que se usan zonas de cobre. Los resultados obtenidos son los que se observan en las siguientes imágenes:

**Placa del circuito digital (capa delantera y trasera respectivamente)** 6cm * 6.5cm
<p align="center">
<img width="300" alt="circ1" src="https://user-images.githubusercontent.com/85375999/177228372-ee8c0627-26ec-4e69-ad5a-315fda23cb33.png">
<img width="300" alt="Captura de Pantalla 2022-07-05 a la(s) 7 57 33 a m" src="https://user-images.githubusercontent.com/47487793/177332990-dee83c1b-b78b-4e17-84ed-f5bb6397bdf2.png">
</p>

**Placa del circuito del desmagnetizador (capa delantera y trasera respectivamente)** 7cm * 5.7cm
<p align="center">
<img width="300" alt="circ2" src="https://user-images.githubusercontent.com/85375999/177228554-92c92da0-49ea-47f6-999e-c20bdd3d19dc.png">
<img width="300" alt="Captura de Pantalla 2022-07-05 a la(s) 7 56 12 a m" src="https://user-images.githubusercontent.com/47487793/177332770-2689ebe8-f886-4f88-9eb3-5b0939aa40d3.png">
</p>

