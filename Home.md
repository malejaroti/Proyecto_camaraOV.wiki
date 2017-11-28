# PROYECTO FINAL ELECTRÓNICA DIGITAL 2
_María Alejandra Rodríguez Tibaná (maarodriguezti@unal.edu.co),_
_Nestor Andres Duran Calderon (naduranc@unal.edu.co),_
_Rafael David Pacheco Sastoque (rdpachecos@unal.edu.co)_

**I. INTRODUCCIÓN**

Este documento presenta de forma organizada los requerimientos y características del proyecto encargado en agilizar el procedimiento de préstamo de equipos de los laboratorios de ingeniería de la universidad Nacional de Colombia. El proyecto se dividió debido a su extensión y se distribuyo en 3 grupos de laboratorio, cada uno encargado de un modulo del sistema.
A continuación se mostrará el desarrollo para el montaje del módulo de la cámara, encargado de tomar la foto del estudiante solicitante al momento que se lee el código de su carné con el lector RFID. 

**II. PROBLEMA**

El proceso de préstamo de equipos en los laboratorios de ingeniería de la Universidad Nacional de Colombia es muy demorado y poco eficiente; muchas veces se generan filas innecesarias haciendo que se congestione y se pierda tiempo de la realización de las prácticas. Adicionalmente el espacio es muy estrecho y no se cuenta con lugares adecuados para disponer los equipos mientras se espera el momento de entrega. Además la metodología que utilizan a la hora de registrar quien y que equipos se prestan es obsoleta dado que todo se hace de manera manual por parte de los laboratoristas y se emplea una cantidad considerable de papel para los formatos de préstamo.Cabe mencionar también, que no existe una medida de seguridad suficiente para llevar el control, puesto que en el afán del préstamo muchas veces se opta por permitir que la persona que solicita los equipos pueda dejar un carné que no sea el suyo, lo cuál podría generar graves inconvenientes en caso de pérdida o robo. 

**III. SOLUCIÓN PROPUESTA**

Se propone usar una cámara para tomar una foto al estudiante que solicita el préstamo de manera que se pueda llevar un registro más estricto. Los requerimientos técnicos de esta propuesta son:

* Tarjeta programable Matrix Creator 
![Matrix Creator](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/creator-front-back.png)

* Cámaras OV3640- OV7670 *
* Raspeberry Pi

![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/raspi.jpg)

* Arduino
* Protoboard, jumpers, resistencias
* SoC Lattice LM32 

*A lo largo de este documento se explicará porque la necesidad de usar dos cámaras diferentes

** IV. DESARROLLO DEL PROYECTO **
Inicialmente se deben identificar cuales son las características básicas de la OV3640 y su funcionamiento.
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV3640%20Frontal.jpg)
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV3640%20Frontal.jpg)

 
![Señales de entrada y salida de la cámara OV3640](https://github.com/Nestor0120/ProyectoDigital2/blob/master/Documentos%20y%20bibliografia/OV36401.png)

![Señales de la cámara](https://github.com/Nestor0120/ProyectoDigital2/blob/master/Documentos%20y%20bibliografia/OV36402.png)

![Clock](https://github.com/Nestor0120/ProyectoDigital2/blob/master/Documentos%20y%20bibliografia/clock1.jpg)

![Frontal OV7670](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV7670-Frontal.jpg)
