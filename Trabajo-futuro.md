
## MQTT

A pesar de que al realizar las pruebas con el MQTT fue posible establecer una conexión con el Sistema de información, transmitir mensajes codificados en una estructura JSON, y recibir mensajes codificados en estructura JSON por separado, no se logro conseguir un funcionamiento estable y confiable, sino que durante la comunicación se presentaban en ocasiones errores y excepciones en el código que hacían que el programa se detuviera.

Estas excepciones se ocasionaba porque el programa intentaba recibir un mensaje, pero si el sistema de información aun no lo enviaba se se producía el error. 

Con esto en mente el trabajo futuro consiste en perfeccionar el uso de MQTT para que sea mas estable robusto y confiable, y asi lograr el funcionamiento deseado del dispositivo.
 