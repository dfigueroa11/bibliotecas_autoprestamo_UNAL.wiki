## Protocolos de autenticación de Libro 

Para validar los datos como autor, fecha, edición y otros datos

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/biblioteca.PNG)

de esta forma se puede relacionar el inventario, con cada una de  las etiquetas, nuestro sistema pretende almacenar esta información en la base de datos central y hacer un requerimiento, cada vez que se detecte el libro, para saber si puede ser prestado o no, o si el usuario lo quiere retornar

Actualmente la biblioteca tiene estas etiquetas: [1]

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/libro.jpg)

| Característica | Descripción  |
| ------------- | ------------- |
| Protocolo	|ISO/IEC15693 y 18000-3|
|Frecuencia	|Todo el mundo HF 13,56 Mhz|
|Chip	|ICODE®SLIX ICODE SLI(ICODE 2)|
|Memoria|	UID8ByteUID 64bit|
|Retención de datos|	10 años|
|Los ciclos de programación|	100.000 ciclos|
|Anti-colisión de la	Soporte de múltiples etiquetas de lectura|

Como es un protocolo más costo y el lector supera los costos para realizar un prototipado con el mismo módulo 522, se usará una etiqueta diferente, pero que cumple con las condiciones de lectura de un RFID, sin embargo es de aclara que para un proyecto de implementación física, se debe cambiar este lector por los mismo protocolos de la etiqueta:

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/slb01_2.jpg)

| Característica | Descripción  |
| ------------- | ------------- |
|Distancia de Lectura| 100mm.|
Frecuencia| 13.56 MHz.|
Protocolo| ISO14443 e ISO15693|
Chipset| Ultralight,  Classic 1K, I.CODE SLI.|
Temperatura| -10ºC ∼ 50ºC.|
Dimensiones| 45mm x 25mm.|

[1] Spanish.alibaba.com. 2022. Iso15693 Pegatina Para Libros De Gestión De Mantenimiento. [online] Available at: <https://spanish.alibaba.com/product-detail/Iso15693-Sticker-for-Books-Management-Self-1600097290592.html> [Accessed 28 April 2022].

[2] Sigma Electrónica. 2022. SLB01 - Sigma Electrónica. [online] Available at: <https://www.sigmaelectronica.net/producto/slb01/> [Accessed 28 April 2022].