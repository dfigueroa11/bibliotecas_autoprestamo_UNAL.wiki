# Autopréstamo de libros

Con el objetivo de construir un campus inteligente dentro de la Universidad Nacional de Colombia-Sede Bogotá se busca suplir algunos de los servicios que son ofrecidos a la comunidad universitaria, dentro de los que se encuentra el autopréstamo de libros por parte de la Red de Bibliotecas dentro del campus universitario.

El proceso de autopréstamo de libros en las bibliotecas contempla un antes, durante y después de la experiencia del usuario, como se muestra a continuación:

![image](https://user-images.githubusercontent.com/70990883/164366780-317ffe7e-db18-4e8a-b064-e36025364265.png)

Antes de realizar el préstamo, el usuario se acerca a la Biblioteca en busca de un libro y el respectivo punto de autopréstamo del piso, pero se encuentra con el problema de que no hay suficientes maquinas de autopréstamo dentro de la biblioteca; después se dispone a realizar el préstamo del libro por medio de las maquinas de autopréstamo existentes, donde se le permite identificarse y al mismo tiempo registrar el libro , encontrando que debe realizar diferentes procesos de autenticación como lo son su documento de identificación, usuario y clave institucional; como ultimo paso se retira el libro de la biblioteca para posteriormente devolverlo a la Biblioteca, donde se puede encontrar con problemas como una mala desmagnetización del libro o la no disponibilidad de puntos de devolución.




Partiendo del anterior análisis del viaje que debe hacer el usuario para poder realizar el autopréstamo de un libro, se define la problemática y un primer acercamiento a la solución:

![image](https://user-images.githubusercontent.com/70990883/164368591-d57464b9-8dc5-4ffd-865a-16199c7248fe.png)


# Antecedentes 
Para poder llegar a posibles soluciones, se evalúa como se realiza el proceso de autopréstamo actualmente, identificando las limitaciones y posibilidades de mejora del sistema



# Limitaciones de la problemática 

Emanuel 



# Soluciones iniciales


## Casilleros
Como una de las primeras opciones de solución planteadas para la problemática, se pensó en un dispositivo electrónico implementado por casilleros que permitiera una mejor organización de los libros tanto para la recepción como entrega de prestamos.
Con un sistema de casilleros el usuario estaría en capacidad de solicitar un préstamo de manera remota, siendo que únicamente necesario el que lo recogiese en el casillero destinado para el donde se encontraría previamente colocado el artículo que hubiera solicitado.
Así mismo, al momento de devolver un libro en préstamo se tendían los correspondientes casilleros por piso de biblioteca, en donde el usuario únicamente debería colocar su devolución en el casillero asignado que se desbloquearía dependiendo del piso al que pertenece, posterior al haber realizado la devolución en una máquina de préstamo de la biblioteca.
Un bosquejo de la implementación se encuentra en la imagen a continuación 

![image](https://user-images.githubusercontent.com/85375999/166165783-a099c6bd-0ab2-4e4d-9a6b-3effa6564a48.png)

Las ventajas de esta implementación son las siguientes :
- Mayor facilidad al momento de recoger un libro, ya que se puede hacer de forma remota la solicitud y únicamente se toma de un casillero.
- Ayuda en la organización de los libros o material devuelto por piso, para facilitar su recolocación en la biblioteca.

Las desventajas que trae consigo la implementación son:
- Necesidad de los operarios de la biblioteca de colocar los libros en los casilleros correspondientes para su préstamo, teniendo entonces que asignárseles más labores a ellos fuera de las que normalmente poseen.
- Se crearían problemas de logística en cuando a por ejemplo material no recogido que se mantenga en los casilleros.
- Posible existencia de problemas de seguridad respecto al bloqueo de los casilleros en casos de que falte la alimentación eléctrica en el edificio. Dado que los libros se mantendrían desmagnetizados dentro de los casilleros, una falla en el mecanismo de seguridad del casillero permitiría que los libros fueran extraídos y sin posibilidad de ser detectados al salir de la biblioteca.
- Es una solución que sobre complejiza la problemática como tal.  

Estos inconvenientes provocaron que la solución no fuera finalmente tomada en consideración como la definitiva para el proyecto.

## Máquina exclusiva de devolución

Como alternativa de solución se plante adicionalmente la creación de un maquina de autodevolución situada en el exterior de la biblioteca, de manera que cualquier persona pudiera tener acceso a ella sin necesidad de hacer ingreso a la biblioteca como tal agilizando los procesos de devolución.

Como ventajas de esta implementación se consideraron las siguientes variables:
- Se considera que se agiliza el proceso de devolución al no tener que acceder a la biblioteca y no depender de la asistencia de los bibliotecarios
- Se disminuye el aforo dentro de las bibliotecas, esto con el fin de tomar en cuenta las recomendaciones realizadas por el ministerio de salud en el marco de la pandemia.
- Este sería un servicio que estaría activo las 24 horas al ser independiente de los horarios de funcionamiento de las bibliotecas.

Sin embargo, es necesario mirar también los inconvenientes de esta alternativa:
- Al ser un servicio expuesto a las afueras de la biblioteca podría tener inconvenientes de seguridad ya que cualquier persona puede tener acceso físico al sistema
- No se considera realmente necesario que este sea un servicio que deba estar habilitado las 24 horas del día, por lo cual podría ser un desperdicio de energía en especial porque la universidad no se encuentra abierta de manera ininterrumpida.
- Se podría estar poniendo trabajo extra a los bibliotecarios, ya que es necesario recoger los libros desde el punto de devolución e ingresarlos a la biblioteca. Esto dificultaría la labor de los trabajadores y no sería entonces un sistema muy efectivo.

Finalmente al realizar un balance entre lo positivo y lo negativo de esta alternativa se decide descartar la opción de una máquina de devolución exclusiva

## Máquina 2 en 1

Diego 



# Elección de de la solución 

Diego 
 
