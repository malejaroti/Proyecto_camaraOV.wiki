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

**IV. DESARROLLO DEL PROYECTO**

Inicialmente se deben identificar cuales son las características básicas de la OV3640 y su funcionamiento.
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV3640%20Frontal.jpg)
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV3640%20trasera.jpg)

Como se puede ver en las imágenes esta cámara viene en un pequeño empaque tipo huella. Es un sensor de imagen de baja tensión, alto rendimiento de 1/4 de pulgada, y con una resolución de visualización máxima de 2048x1546 pixeles, es decir formato QXGA(Quad extended graphic array) que se traduce en 3.1Megapixeles. Para el control de esta camara existen dos interfaces posibles; la primera es la interfaz MIPI y la segunda es un protocolo propio de Omnivision conocido como SCCB.

Explicaremos brevemente en que consiste cada uno.
* **Interfaz MIPI**
La "Mobile industry processor interface" es un protocolo bidireccional de alta velocidad destinado principalmente a la transmisión de imágenes y video entre cámaras y hosts dentro de una red de dispositivos M-PHY basados ​​en UniPro y multicapas. Funciona mediante puerto serial. Adicionalmente a través de esta interfaz( más especificamente la de comunicación de interprocesadores (ICP))se pueden conectar una segunda cámara sin necesidad de un puerto dual serial.

* **SCCB** Por otro lado el SCCB o Serial camera control bus es un protocolo diseñado por Omnivision y es el clon del protocolo I2C, de hecho de acuerdo a la documentación que encontramos, esta cámara puede comunicarse mediante I2C teniendo algunas precauciones a la hora de conectarla. Cabe resaltar que esto es usado para el manejo de registros de la misma. 

**III. SEÑALES DE ENTRADA Y SALIDA**

Para el manejo apropiado de la cámara es necesario poder determinar las señales de entrada que esta requiere para su funcionamiento. De igual manera se debe poder leer las señales que la cámara arroja teniendo en cuenta la frecuencia que manejan y lo que cada una de ellas significa. En la figura se muestra el diagrama de funcionamiento de la cámara OV3640 y cada una de las señales que componen la toma de las imágenes.

![Señales de entrada y salida de la cámara OV3640](https://github.com/Nestor0120/ProyectoDigital2/blob/master/Documentos%20y%20bibliografia/OV36401.png)

Vemos entonces que las señales que se tienen son:

* **Señales de entrada de la cámara:**

*XVCLK
*PWDN
*Reset
*FREX
*SCL
*SDA

De estas señales nos concentraremos por ahora en la XVCLK y en el Reset.

La señal XVCLK es un reloj de entrada que debe tener un valor de 25 MHz, esta señal se generó a través de la FPGA, como la Matrix Creator posee un reloj de 50 MHz entonces se realizó un divisor de frecuencia a la mitad de esta para cumplir con los requisitos. Este divisor sale del pin P81 de la Matrix. 


* **Señales de salida de la cámara:**
*GPIO
*STROBE
*VSYNC
*HREF
*PCLK
*Data

De estas señales nos vamos a concentrar en VSync, HRef, PClk y Data, que son las que componen la señal del píxel tomado. Cuando la cámara está siendo controlada por la interfaz DVP (Digital Video Port) se envían 10 bits de datos de salida en paralelo, sin embargo los formatos de las imagenes se expresan tan solo en 8 bits (del 2:9), es decir por Bytes. Dependiendo el formato un pixel puede ser un byte o dos.

Inicialmente VSync debe estar arriba indicando que no ha empezado a capturarse la imagen, unos tiempos (como se indica en el diagrama y en la tabla de tiempos) después del flanco de bajada Href sube y esto indica el inicio de una fila de la matriz de píxeles, simultaneamente la lectura de datos es válida. Cuando Href baja indica que se debe pasar a la siguiente fila, una vez Vsync vuelve a subir significa que ya se recorrió todo el arreglo (frame). Para verlo más claramente a continuación se tiene el diagrama de tiempos 

![Señales de la cámara](https://github.com/Nestor0120/ProyectoDigital2/blob/master/Documentos%20y%20bibliografia/OV36402.png)

En la siguiente tabla se ve más especificado la duración de cada estado de la señal, todos estos tiempos están relacionados a "tp" que en este caso es 17,86 ns, o en frecuencia 56MHz.

![Tabla tiempos](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV36401.png)

**MATRIZ DE PIXELES**

Dentro de la matriz de sensores de la cámara se tiene una zona valida de pixeles, el resto de píxeles pertenecen a una región muerta donde se encuentran los dummy pixel que se utilizan para sincronización de las líneas y para poder solucionar algunos problemas físicos de los sensores. En la figura se muestra el tamaño real de la cámara en pixeles aprovechables 

![Matriz](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/Matriz%20pixeles.png)

La matriz de sensores es de 2072 columnas por 1568 filas, es decir 3'248.896 pixeles, de estos los píxeles activos están dentro de una región de 2048 columnas con 1536 filas, para un espacio de píxeles de  3'145.728, es decir los 3.1 Mpíxeles de resolución que indica el fabricante que posee la cámara.

**RESULTADOS OBTENIDOS**

Se alimento la cámara con la tensión requerida de 3,3 V y por medio del divisor de frecuencias de la FPGA se alimentó la señal XVCLK y se intentó obtener la señal PCLK. A continuación se muestran los resultados obtenidos 


![Clock](https://github.com/Nestor0120/ProyectoDigital2/blob/master/Documentos%20y%20bibliografia/clock1.jpg)

De acuerdo al datasheet de la cámara estos deberían ser los tiempos de la señal PCLK respectivamente para la toma de cada dato.

![PCLK](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV36402.png)

Como se puede observar las señales en el osciloscopio no concuerdan para nada con lo esperado y después de varios intentos en otros osciloscopios, alimentando directamente la Raspberry desde una toma corriente, sacando la señal de 25MHz con un generador de señales, no logramos que la cámara respondiera como debía. Cabe resaltar que estos problemas podrían deberse a que la documentación de esta cámara es escaza, tan así que la huella no tiene el pinout impreso, y tampoco la encontramos en Internet. Por lo que debimos guiarnos de los de otras camaras. 

En medio de esto, encontramos que el modelo OV7670 era mucho más usado y con mayor documentación, así que bajo la intención de lograr sacar adelante el proyecto, optamos por cambiar nuestra cámara por esta.

**OV7670**
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV7670-Frontal.jpg)
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/OV7670-Trasera.jpg)

Esta cámara también es de la familia Omnivision, a diferencia de la 3640, el sensor de imagen es de solo 656x488 (formato VGA), de los cuales 640X480 son activos, es decir 307200 pixeles.  No cuenta con protocolo MIPI. Solo cuanta con 8 bits de data. A continuación el diagrama de bloques para mayor detalle: 
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/Camaraint.png)

En cuanto a las imágenes, el formato por defecto es monococromático donde cada pixel puede tener un valor entre 0 y 255, siendo 0 el negro y blanco el 255.

**Pruebas OV7670**
Nuevamente lo primero fue comprobar si la cámara servia, para esto realizamos nuevamente la prueba de señales. En este caso la frecuencia que le entra a XCLK podía ir de 10 a 48MHz, con una frecuencia típica de 24MHz, nosotros optamos por 25MHz para poder usar el código que ya teníamos. Un elemento diferenciador en esta prueba fue el hecho de contar con un pinout oficial (inclusive impreso en la huella) que nos daba la seguridad de estar conectando las sondas y alimentado los pines correctament. Esto es lo que obtuvimos al intentar visualizar PCLK.

![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/pclk.jpeg)
De nuevo la señal salía algo distorsionada, pero ahora es un poco más claro y parecido a lo esperado. Los datos en pantalla se ven algo confusos pero la frecuencia era de 29MHz. SIn embargo de acuerdo al datasheet la frecuencia que esta debería tener es de aproximadamente 35.7Mhz o en periodo 28ns. Por lo que se podría concluir que si bien la cámara funciona y genera algo, seguíamos teniendo fallos.

Así que procedimos a probar otra alternativa y a hacer las pruebas con el Arduino UNO
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/arduino%20uno.jpg)

Para esto nos basamos en un tutorial que encontramos en esta pagina : "http://www.instructables.com/id/OV7670-Arduino-Camera-Sensor-Module-Framecapture-T/"  donde dan un paso a paso para probarla. Sin embargo después de múltiples intentos por varios miembros del equipo, no logramos capturar la imagen, y en este momento aun desconocemos el porque. A continuación una imagen de lo que se esperaba obtener (sacada de esta página) 

![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/pruebaconsola.jpg)

y esto fue uno de los resultados obtenidos, donde se puede evidenciar que se queda esperando la imagen pero nunca la captura.
 ![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/pruebafallo.jpg)


**IMPLEMENTACIÓN EN EL PROCESADOR LM32**

Dado que todas las primeras pruebas fueron infructuosas. Como última medida optamos por ir directamente a probar con el procesador y la matrix directamente. Cabe resaltar que no se menciono al inicio de este documento por cuestiones de orden, pero los primeros acercamientos a la cámara no fueron usándola físicamente sino, intentando analizar y entender algunos programas montados en la red que usaban modelos similares. El primer proyecto de referencia fue el que se encuentra en este link "https://embeddedmicro.com/tutorials/mojo-fpga-projects/hexapod/blob-tracking" donde se hacía uso de la OV2640 para un robot seguidor. Sin embargo, se nos complico mucho el entendimiento del mismo por varios factores: 

*1. En el curso se pretende aprender a trabajar desde consola, para adquirir habilidades y claridad al momento de usar herramientas como lo son el ISE de Xilinx  (el cual trabajamos en el curso anterior). Este proyecto que tomamos de referencia utiliza códigos autogenerados por Xilinx, que si quieren implementarse fuera del programa, implica la descarga de librerías y conectar archivos que ni siquiera logramos encontrar en su totalidad.

*2-Optamos por desistir de usar este código, y en cambio entender cuales y para que eran esos archivos, de manera tal que pudiéramos desarrollarlos nosotros mismos. Estos resultaron siendo los archivos vinculados a la FIFO, la cual es la memoria que se requiere (teoricamente en ambas cámaras) para almacenar los pixeles que se reciben.
La explicaremos a partir de esta imagen 

![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/ejemplo%20FIFO%202.jpg)

Básicamente es una memoria tipo pila en la que lee lo almacenado en el mismo orden en el que se escribió. La intención de usarla en estas cámaras es que en ningún momento la velocidad de escritura sea mayor a la de lectura puesto que la memoria se llenaría y no se procesarían los datos de manera correcta. De ahí su nombre "First in first out".

Si embargo el concepto era muy nuevo para nosotros y no logramos implementar algo util, dado que si bien no entendimos bien como funcionaba al momento de escribir el código. El mayor problema era que aun si la haciamos no tendríamos como probarla aún pues, la máquina de estados ( basada en el diagrama de tiempos) aún no estaba creada.

Así que con ayuda de este repositorio : "https://github.com/linavejarano/pH-y-teclado/wiki/Medici%C3%B3n-de-pH-y-teclado" a nombre de Lina Vejarano, Nathaly Ruiz y Nelsón Díaz.
Obtuvimos la máquina de estados, para la captura de la imagen:
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/estados_camara.png)

Ahora bien, esta maquina funciona en teoría y prueba de eso, es lo que puede observarse en minicom, donde los datos de los pixeles, se envian por serial. Sin embargo la imagen nunca pudo ser visualizada dado que tampoco fue posible implementar la fifo, y como alternativa se planteó una memoria RAM, dentro del procesador, lo cual presentaba el inconveniente de que era posible que por el poco espacio con el que este cuenta, la imagen no cupiera en el mismo.

Una posible solución sería intentar implementar un periférico de SD para almacenar la imagen en la misma. Sin embargo nosotros hasta la fecha no hemos hecho dicha prueba.


En cuanto a la integración con el procesador se tuvo en cuenta que debía añadirse el periférico de la cámara. 
![Diagrama Lm32](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/BloquesLM32.png).

Así que se modifico la estructura de las carpetas del lm32 para su integración.
 
*Modificaciones carpeta RTL*
-Se añadió la carpeta wb_camera. Dentro de esta se encuentra:
1. "camara.v" el cual es un archivo de verilog donde se instancian: un modulo de camara y otro de ram.
2. "camara1.v" : Contiene la máquina de estados para la captura.
3. "ram_cam.v": La memoría donde se supone se hace las veces de fifo, y se hacen procesos de lectura y escritura de acuerdo a si es dataIn o dataOut

*Modificaciones carpeta FIRMWARE*
Se añade la carpeta "camera". Esta contiene además de los archivos por defecto de un periférico, tres archivos muy importantes:
*soc-hw.c : En este archivo se crean las funciones para la inicializacion de la cámara, para la captura de datos y para el fin de captura.
![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/socc%20camara.png)
*soc-hw.h : Aquí se instancian las funciones creadas en el archivo anterior.

![](https://github.com/malejaroti/Proyecto_camaraOV/blob/master/soch%20camara.png)

*main.c: Donde se llaman estas funciones 




