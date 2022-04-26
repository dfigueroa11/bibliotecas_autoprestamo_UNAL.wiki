
### Miconcontrolador/ Microprocesador

El microcontrolador será el encargado de recibir, procesar y manipular la información del proceso que se realiza con el autopréstamo. Conociendo el proceso descrito en la sección anterior, establecimos una lista de posibles herramientas a utilizar.  

|  | ESP32 | Onion Omega 2 |
| :---:         |     :---:      |          :---: |
| Procesador   |  32-bit Xtensa LX6 de doble núcleo 240 MHz    | CPU MIPS de 580 MHz   |
| Memoria RAM     | 520 KiB SRAM     |64 MB     |
| Almacenamiento    | 	520 KB     | 16 MB      |
| Voltaje de funcionamiento     | 3.3 V      | 3.3 V     |
| WIFI     | 802.11 b/g/n      | 2.4 Ghz  b / g / n     |
| GPIOs     | 13       | 15     |

### Distribución de recursos de la ESP32

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/ESP32.jpg)

![Referencia](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.formacionprofesional.info%2Flos-modulos-esp32-y-lora-mas-vendidos%2F&psig=AOvVaw1jBdXjaZBCsjzVAEg_XZ78&ust=1650600058190000&source=images&cd=vfe&ved=0CAwQjRxqFwoTCJj3u8SipPcCFQAAAAAdAAAAABAJ)

### Distribución de recursos de la ESP32

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/Omega2.png)

### Firmware

Conociendo los recursos de hardware que tenemos, ahora nos disponemos a elegir el firmware que podemos cargar. Para la ESP32 existe más documentación y soporte de la comunidad para Micropython y para C++. Analizaremos las diferencias entre ellos:

| MicroPython | C++ |
| ------------- | ------------- |
| Se instala una sola vez, y para acceder al código de y hacer modificaciones sólo se accesa a un sistema de archivos  | El proceso de compilado y enlace del programa se hace cada que se cambia el código, así como el proceso de flasheado  |
| Se pueden agregar tantas librerías o scripts como uno desee. El número sólo está limitado por la memoria flash del dispositivo | La compilación del programa puede demorar más entre más librerías se incluyan  |
|La ejecución del archivo principal main.py va después del archivo boot.py | El archivo de programa se compila a lenguaje máquina, lo que lo hace más eficiente, pero menos portable|

### Eficiencia y velocidad
- Los programas hechos en MicroPython se ejecutan desde bytecode compilado, que es un código de abstracción intermedia del lenguaje máquina.
- De ser necesario, para mejorar el rendimiento de un programa se puede agregar módulos de código en C o ensamblador.
- Se puede utilizar un Modo de Interprete Interactivo (Interpreter Interactive Mode) para probar el código escrito y verificar que funcione como deseamos; también conocido como REPL (read-eval-print-loop).

Información tomada de : ![image](https://blog.330ohms.com/2020/07/17/comparativa-arduino-v-s-micropython-para-el-esp32/)

### Referencias 

[1] https://www.luisllamas.es/que-es-mqtt-su-importancia-como-protocolo-iot/
[2] https://a3m.eu/es/tarjeta-mifare
