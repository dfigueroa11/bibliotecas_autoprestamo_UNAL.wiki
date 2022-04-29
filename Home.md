# Autoprestamo de libros

Con el objetivo de construir un campus inteligente dentro de la Universidad Nacional de Colombia-Sede Bogotá se busca suplir algunos de los servicios que son ofrecidos a la comunidad universitaria, dentro de los que se encuentra el autoprestamo de libros por parte de la Red de Bibliotecas dentro del campus universitario.

El proceso de autoprestamo de libros en las bibliotecas contempla un antes, durante y despues de la experiencia del usuario, como se muestra a continuación:

![image](https://user-images.githubusercontent.com/70990883/164366780-317ffe7e-db18-4e8a-b064-e36025364265.png)

Antes de realizar el prestamo, el usuario se acerca a la Biblioteca en busca de un libro y el respectivo punto de autoprestamo del piso, pero se encuentra con el problema de que no hay suficientes maquinas de autoprestamo dentro de la biblioteca; después se dispone a realizar el prestamo del libro por medio de las maquinas de autoprestamo existentes, donde se le permite identificarse y al mismo tiempo registrar el libro , encontrando que debe realizar diferentes procesos de autenticación como lo son su documento de identificación, usuario y clave institucional; como ultimo paso se retira el libro de la biblioteca para posteriormente devolverlo a la Biblioteca, donde se puede encontrar con problemas como una mala demagnetización del libro o la no disponibilidad de puntos de devolución.




Partiendo del anterior analisis del viaje que debe hacer el usuario para poder realizar el autoprestamo de un libro, se define la problematica y un primer acercamiento a la solución:

![image](https://user-images.githubusercontent.com/70990883/164368591-d57464b9-8dc5-4ffd-865a-16199c7248fe.png)


# Antecedentes 

Emanuel y yo (Alejandra)


# Limitaciones de la problemática 

Emanuel y yo (Alejandra)



# Soluciones iniciales


## Casilleros
Danny


## Máquina exclusiva de devolución
Ferdy


## Máquina 2 en 1 xd

Diego 



# Elección de de la solución 

Diego 
 

Dentro de las problematicas principales destacan los problemas de integración entre los diferentes sistemas que tiene la universidad, no hay suficientes puntos de autoprestamo y la poca robustez del sistema existente. De igual modo, como solución se propone la conexión de nuevos puntos de autoprestamo optimizados y bioseguros, ademas de construir un sistema replicable y escalable más economico.


Teniendo en cuanta lo anterior, se construye el proceso que debe seguir el usuario para hacer uso de las maquinas de autopretamo:
1. Colocar el libro en la plataforma de lectura
2. Colocar el carné en el dispositivo lector
3. Conexión con la base de datos del SINAB
4. Autenticación biométrica
5. Desmagnetización y registro de préstamo en la base de datos
6. Muestra de mensaje de prestamo realizado

De igual manera, se construye el proceso para la autodevolución:
1. Colocar el libro en la plataforma de lectura
2. Conexión con la base de datos del SINAB
3. Magnetización y registro de devolución en la base de datos
4. Muestra de mensaje de entrega realizada
5. Entrega y clasificación del libro por piso.

Sin embargo, no solo se consideran las acciones o tareas del usuario, también las que realizara el sistema, por ello se construye el diagrama de flujo del sistema que se muestra a continuación:

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/flujo_bibliotecas.png)

El flujo anterior sigue de cerca las decisiones y tareas que se dan en el sistema para cumplir con lo que pide el usuario para un buen préstamo del libro.

A partir de lo anterior, se construye un diagrama de flujo de caja negra, en donde se integran las diferentes partes o divisiones que tendra el sistema, que seran explicadas con mayor detalle más adelante, el diagrama ilustra el proceso de autenticación de libro y usuario, la demagnetización del libro, la integración y visualización del proceso en un solo paso, además de la comunicación del sistema con el sistema de información y la alimentación:

![image](https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL/blob/main/images/diagrama_bloques.png)

Para ser mas especificos, el proceso de autenticación del libro y usuario comprende el uso de lectores RFID para ambos que permitiran emitir un numero hexadecimal que sera el identificador unico del libro o del usuario, al realizar la comunicación con el sistema de información y realizar un constraste con las bases de datos del proyecto, se podra identificar el estado del usuario y de los libros para poder realizar un correcto autoprestamo. Ademas del proceso de autenticación se tiene un proceso que brinda la seguridad al sistema dado por el desmagnetizador, que como su nombre lo indica desmagnetiza la cinta de seguridad que tienen los libros y que permite saber a la salida de la biblioteca si un libro tiene el permiso de salir de las instalaciones, ademas de la verificación biometrica, con la clave institucional que es unica de cada miembro de la comunidad universitaria. El sistema se complementa con un modulo de alimentación que permitira el funcionamiento de todo el sistema en conjunto.

Para un correcto funcionamiento, se tiene en cuenta las siguientes especificaciones:

Dentro de las especificaciones de funcionamiento se encuentra que el sistema debe cumplir con las siguientes tareas:

- Mostrar en pantalla información instructiva para el usuario como los pasos a seguir en el proceso
- Identificación del usuario por medio del carné universitario (tarjeta TIUN)
- Verificación de seguridad con clave de correo institucional
- Identificación del libro gracias al sticker RFID 
- Comunicación con el sistema de información de las bibliotecas ALEPH
- Se mostrará la información general del préstamo, permitiendo que el usuario acepte y se da la notificación del préstamo 
- Desensibilización de bandas magnéticas de seguridad del libro
- Recopilación de información para poder generar estadísticas del autopréstamo por cada una de las bibliotecas.
- El proceso de auto devolución conserva el mismo principio de funcionamiento del autopréstamo, con el único cambio de que se hace una sensibilización de las bandas magnéticas de seguridad del libro devuelto y la clasificación por casilleros, según el piso donde se encuentra ubicada la estantería del libro

Dentro de las especificaciones físicas se encuentra que el sistema debe hacer uso de los siguientes dispositivos:

- Lectores RFID
- Desensibilizador de bandas magnéticas
- Indicadores visuales como orientación en las partes de identificación del usuario y donde poner el libro 
- Seguridad del sistema (No hay acceso a la estructura interna de la maquina, solo con una llave o detector de credencial)
- Conexión eléctrica o alimentación de energía

Dentro de las especificaciones eléctricas, el sistema deberá cumplir con:

- Normas de compatibilidad electromagnética 
- Normas sobre la conexión de la alimentación
- Comunicaciones con los lectores a la salida
- Normas de diseño PCB para evitar cortos circuitos

Por último, lo que respecta a las especificaciones legales y éticas, se tendrán presente:
- La Ley de protección de datos
- El cumplimiento de normas: CE(normatividad seguridad europea), RCM(Norma SAE JA1011 de mantenimiento centrada en la fiabilidad), ETSI(Instituto europeo de normas de telecomunicaciones), FCC(Comisión federal de comunicaciones, encargada de establecer límites en las frecuencias), ADA(Norma de accesibilidad de personas con discapacidad), DDA, ETL(certificación de seguridad eléctrica) , todas estas normas son las que tienen las maquinas de autoprestamo que actualmente son utilizadas.

Cabe resaltar que se realizaron cambios en el alcance del proyecto, teniendo en cuenta que se busca hacer un sistema piloto, así que las bases de datos serán creadas por el sistema de información con información de los estudiantes del curso como usuarios, así no se tendría la comunicación con el sistema de información de bibliotecas o tener que extraer toda la información de la tarjeta TIUN, se usaría la información de las bases de dato asociadas a una serie de numero y letras que se comportan como identificación para cada uno de los libros y usuarios. Además de esto se realizan los siguientes cambios:
- Comunicación y extracción de la información de las bases de datos del sistema.
- La segunda comprobación de identidad del usuario se realiza por medio de la clave institucional.
- Interfaz de usuario con el uso de pantalla y teclado
- La conexión eléctrica y la alimentación del sistema debe tener seguridad ante errores del usuario
- Los procesos donde es participe el usuario, deben ser intuitivos para la fácil ejecución de las tareas.
- Se tienen en cuenta las normas de Reciclaje de dispositivos eléctricos y electrónicos.


