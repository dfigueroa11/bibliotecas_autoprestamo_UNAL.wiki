# Pruebas Físicas

Un producto electrónico, en su etapa de prototipado, debe pasar por una serie de pruebas que demuestren su correcto funcionamiento. Estas _pruebas funcionales_ comprenden una gran gama de revisiones, desde la comprobación de señales hasta la de corto circuitos.

Dentro de la industria puede ser necesario realizar cambios al propio diseño para realizar las comprobaciones requeridas; esto implica acoplar o añadir secciones o módulos de prueba, despejar áreas de los elementos, entre otras acciones.

## ¿Cuáles son las pruebas funcionales?
El objetivo de estas pruebas es el de conocer o identificar el estado del pcb, así como los efectos que puedan llegar a afectar la funcionalidad del mismo, como por ejemplo defectos en la manufactura, partes defectuosas o cortocircuitos en las redes. Algunos de estos desperfectos pueden generar:

- **Problemas de integridad de energía:** Fluctuación de voltajes, existencia de ruido de baja frecuencia, entre otros efectos.
- **Distorsión de señales:** Existencia de grandes distorsiones en varias redes, sesgo en señales o comportamientos anómalos.
- **Voltaje o corrientes incorrectos:** Si se emplean elementos incorrectos o en mal estado, se pueden producir tensiones o corrientes destructivas para el dispositivo. 

Existen entonces distintos tipos de pruebas disponibles para las comprobaciones dentro de las PCB, algunas de estas son:

## In-Circuit Testing
El testeo interno del circuito, o por sus siglas en inglés ICT, es el tipo de prueba más robusto disponible. También es conocido como bed-of-nails test (prueba de cama de agujas). En este, una serie de brazos robóticos colocados para simular el diseño de la PCB, energiza y comprueba alimentando distintas secciones de la placa, que corresponden a distintos circuitos de la misma. El proceso ayuda a verificar la integridad de las soldaduras, mientras que la "cama de clavos" empuja a la cama de sondas para iniciar el test.

Para esta prueba puede ser necesaria la implementación de puntos de acceso prediseñados que permitan a las sondas de la ICT hacer las conexiones del circuito. Esta prueba tiene ventajas en cuanto a que puede tener una cobertura superior al 90% de la placa, siendo que cerca del 85% de la prueba está libre de error humano. Todo ello a expensas del alto precio que posee la prueba. A continuación se presenta una imagen de como luce esta prueba:


<p align="center">
<img src="https://user-images.githubusercontent.com/85375999/172255174-079bd1c0-1f7a-40d1-9908-35635fd8c954.jpg" width="300" margin="auto">
</p>

Esta prueba generalmente es empleada para productos que se encuentran en una fase "madura" de su desarrollo, por lo que se espera que no sean necesarias nuevas revisiones, o que estas no impliquen un cambio muy significativo en la placa.

## Prueba de sondas volantes
La _FLying probe Test_ es una prueba menos costosa que la ya mencionada ICT, salvo que la cantidad de revisiones o comprobaciones que puede realizar es menor dado que esta es no energizada. Algunos de los puntos que esta puede revisar son:

- Abiertos
- Corto
- Resistencia
- Capacitancia 
- Inductancia 
- Problemas de diodo

Esta prueba funciona mediante una serie de agujas agarradas a una sonda con movilidad en los ejes x-y, que son situadas con el fin de que coincidan con el archivo CAD. Para ciertas aplicaciones, resulta más conveniente y efectivo en temas de costo, únicamente emplear esta prueba en lugar de la ICT, considerando los gastos y la cantidad de precisión requerida en la prueba.

## Inspección óptica automática

AOI por sus siglas en inglés para _Automated optical inspection_, emplea cámaras bien sea en 2D o 3D para realizar una inspección a través de fotos de la PCB. El programa que controla la prueba se encarga de hacer una comparación detallada entre las imágenes capturadas, y un esquemático computarizado detallado.

<p align="center">
<img src="https://user-images.githubusercontent.com/85375999/172286221-a0b76fa1-9d6d-49e6-8d6e-ea6cb1e2ea1e.png" width="300" margin="auto">
</p>

Este método de prueba puede ser útil para una inspección temprEana de problemas dentro de la placa, sin embargo no ofrece una cobertura completa de los funcionamientos de la placa dado que esta no es energizada durante la prueba. A pesar de la facilidad de la AOI, esta no debe ser empleada como única prueba de rectificación de funcionamiento, sino que se sugiere que sea empleada en combo como:
- AOI y sonda flotante
- AOI e ICT

## Prueba de quemado
Este tipo de prueba es de las más exigentes dentro de la gama de comprobaciones a las que se puede someter una PCB, y generalmente resulta en la **destrucción del prototipo**. El fin de esta prueba es determinar los límites máximos de funcionamiento de la placa, así como la capacidad de carga con el fin de detectar fallas tempranas.

![image](https://user-images.githubusercontent.com/85375999/172288543-337f3847-cf70-41ec-975b-c4bdd0b8c19d.png)

# Pruebas de Software

