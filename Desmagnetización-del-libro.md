## Principio de funcionamiento de las cintas




## Máquinas desmagnetizadoras

Luego de revisar ampliamente el principio de funcionamiento de las cintas anti robo se procede a investigar sobre el método utilizado para magnetizarlas y desmagnetizarlas. 

Al respecto fue posible encontrar información en la patente “DUAL AXIS MAGNETIC FIELD DEVICE FOR CHANGING STATUS OF EAS MARKER”, en donde se informa de un dispositivo capaz de magnetizar y desmagnetizar cintas anti robo, con la ventaja extra de tener la capacidad de funcionar sobre etiquetas que estén con distintas orientaciones con respecto al dispositivo, además el invento tiene la ventaja de poder magnetizar y desmagnetizar cintas que estén puestas en elementos de almacenamiento magnético  (tales como casete) sin dañarlos. 

El dispositivo propuesto utiliza un par de bobinas Helmholtz para generar el campo magnético necesario, y ademas una bobina pseudo solenoidal de forma perpendicular para generar un campo magnético en ella otra dirección, tal como se ve en la siguiente figura, de esta forma se pueden desmagnetizar etiquetas sin importar la dirección de esta. 

<img width="500" alt="ejemplo_bobinas_desmagnetizador" src="https://user-images.githubusercontent.com/47487793/165674575-510e1ec1-cc00-4b73-8341-bde9e6912258.png">

Además la patente describe el tipo de campo al que se debe someter una cinta anti robo para activarla, este debe ser un  campo magnético oscilante que en un primer momento tenga una magnitud de 275 Gauss, y que esta decrezca exponencialmente hasta que el campo sea menor a la coercividad el material magnético, la envolvente debe ser tal que entre picos sucesivos haya una atenuación de entre 30 y 38%. 

Por otra parte para realizar la desactivación de las etiquetas el campo usado no debe ser oscilatorio, por el contrario se busca que la magnitud del campo siga aproximadamente la forma de media onda seno y que el valor pico de dicha onda sea de 275 Gauss al menos. 

Un punto importante de los procesos de magnetización y desmagnetización es que en ningún momento se deben  superar los 560 Gauss, pues a estos niveles de campos magnéticos se pueden dañar los dispositivos de almacenamiento magnético.


Con estos esquemas de activado y desactivado de las etiquetas, la patente asegura que funciona de forma confiable con una gran variedad de cintas usadas en bibliotecas para proteger libros CDs y casetes, entre ellas está “Tattle-tape” que corresponde justamente con el tipo de cintas que utiliza la Universidad Nacional de Colombia.


En cuanto al circuito propuesto en la patente es el que se puede ver a continuación. Su funcionamiento es relativamente sencillo, en primer lugar se encuentra una fuente de tensión DC (elemento 200) y seguido de ella un condensador (elemento 202) cuyo objetivo es mantener estable la tensión DC en todo momento, luego hay un pequeño circuito RLC (elementos 220 222 y 224) que sirven de Snubber contra picos de corriente para el SCR 226. Una vez se activa el SCR 226, el condensador 230 se comienza a cargar, y al llegar a cierta tensión la corriente del SCR se hace 0 y este se apaga, a partir de ese momento el tanque LC (elementos 236 y 230) comienza a oscilar, naturalmente las oscilaciones se atenuándolos con el tiempo y de esta forma se logra desactivar la etiqueta. 

Para el caso de la activación de la etiqueta se utiliza el mismo circuito, pero en vez de permitir que el tanque LC oscile, se enciende el SCR 232 y a travez de él se descarga el condensador, de esta forma se consigue un solo pulso positivo que logra activar la cinta anti robo.


<img width="500" alt="ejemplo_circuito_desmagnetizador" src="https://user-images.githubusercontent.com/47487793/165674571-20d6a429-30ee-457a-8bfa-5f5ca7cf6617.png">
