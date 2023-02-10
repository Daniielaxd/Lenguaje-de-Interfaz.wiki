# Tema 1.-Introducción al lenguaje ensamblador

## 1.1 Importancia de la programación en lenguaje ensamblador 

**Lenguaje Ensamblador:** Lenguaje de bajo nivel para programar en el lenguaje maquina de un procesador, el cual permite tener un control detallado y eficiente del hardware, aunque este requiere de un conocimiento sobre la arquitectura del procesador aunque este puede llegara a ser difícil de leer y escribir.

* **Optimización de rendimiento:** Proporciona un rendimiento mas eficiente que los lenguajes de alto nivel gracias a que nos permite tener un mejor control del hardware.
* **Sistemas embebidos:** Requerimiento de recursos limitado, el tamaño del código es un factor critico.
* **Revisión de ingeniera:** Descompilación y analiza el código para la comprensión del funcionamiento del mismo.
* **Entendimiento profundo del hardware:** Permite una mejor comprensión de la arquitectura y funcionamiento. 

Es un lenguaje de gran importancia y utilidad ya que se sigue usando en muchas áreas especializadas para poder realizar un mejor rendimiento y optimización de recursos.


![](https://3.bp.blogspot.com/-8Dhj405O9VY/WMnPVmG5mrI/AAAAAAAAAMQ/EG7fJrwhtykwyW3UvnIHrdVHghGpTDFNQCLcB/s1600/jk.jpg)

## 1.2 Procesador y sus registros internos

**Componentes principales de una computadora**
* CPU: Es mayormente conocido como el cerebro de la computadora ya que se encarga de realizar cálculos y ejecutar los programas.
* Tarjeta de Madre: Componente principal encargado de mandar y comunicar toda la información a los demás componentes.
* Disco Duro: Es el encargado de almacenar los documentos y archivos de la computadora.
* Tarjeta de Vídeo: Genera la señal del vídeo a la pantalla.
* Fuente de poder: Se encarga de proporcionar la energía a todo la computadora.
* Pantalla: Muestra la información en la computadora.
* Teclado y Mouse: Son los encargados de comunicar al usuarios con la computadora 

**Componetes del CPU**

* Registros: Pequeñas áreas de LA memoria que se utilizan para almacenar y transferir datos. 
* Buses de datos: Son los canales de comunicación del sistema que permiten la comunicación e intercambio de datos entre los componentes.
* Unit Control(Unidad de Control): Es un componente interno el cual se encarga de controlar y coordinar el procesamiento de los datos y la ejecución de instrucciones.
* Arquitectura: Es la que se encarga de definir la forma en que funcionara la CPU, ya sea:
*  Arquitectura Von Neumann. (1946)
*  Arquitectura Harvard. (1950)
*  Arquitectura CISC. (1960s-1970s)
*  Arquitectura RISC (1980s)
*  Arquitectura VLIW (1980s-1990s)
*  Arquitectura EPIC (1990s-2000s)
*  Arquitectura x86 (1978-presente)

![](https://sites.google.com/site/lgiao2018/_/rsrc/1538115880043/unidad-1/1-2-el-procesador-y-sus-registros-internos/q2.jpg)

## 1.3 Memoria principal (RAM)
Este tipo de memoria se utiliza para almacenar temporalmente los datos y programas utilizados en la computadora, esto debido a que cuando se enciende la computadora el sistema operativo y los programas se cargan desde el disco duro hacía la RAM la cual le permite al CPU acceder y procesar los datos de manera mas rápida y al apagar el equipo la información y datos almacenados se perderán de manera automáticamente y no se podrá recuperar, por lo que es recomendado guardar los datos ya sea en el disco duro u otro método de almacenamiento externo.

**Tipos de memorias RAM**
*  SRAM.
*  DRAM.
*  SDRAM.
*  DDR.
*  DDR2 SDRAM.
*  DDR3 SDRAM.
*  DDR4.
*  DDR5 y LPDDR5 (es la versiones más recientes).

![](https://i.ebayimg.com/thumbs/images/g/b90AAOSwgvlh~9e~/s-l300.jpg)

## 1.4 Interrupciones

Las interrupciones son señales que el CPU recibe para detener temporalmente la ejecución de una tarea para atender otra más urgente, pueden ser causadas por diversas razones y fuentes como el teclado o ratón. Cuando esto sucede el CPU guarda el estado actual y ejecuta un programa llamado "Control de interrupciones" el cual se encarga de determinar la fuente de la interrupción y elige el software adecuado para manejarlo. Cuando la interrupción ha sido controlada el CPU regresa al estado anterior y continúa con la ejecución de la tarea interrumpida, este proceso nos permite que múltiples tareas sean atendidas simultáneamente de manera rápida.

Las interrupciones le permiten al SO y a los programas responder de manera eficiente y rápido, ya que sin ellas un programa o tarea debería de esperar hasta que fuera completadas las demás tareas para poder ejecutar una nueva. 

**Existen diferentes tipos de interrupciones como son:**

*  De hardware: Generadas por dispositivos externos al CPU.
*  De software: Generadas por el propio software.
*  De nivel alto: Tienen una alta prioridad y son manejadas de forma inmediata por el CPU.
*  De nivel bajo: Tienen una baja prioridad y son manejadas en el orden que llegan.
*  De servicios: Proporcionan un servicio específico al CPU.
*  De tiempo: Generadas por un timer interno del CPU el cual indican que ha transcurrido un tiempo específico.

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/img4.jpg?w=660)

## 1.5 Llamadas a servicios del sistema

Mecanismo por el que un programa solicita servicios al SO, el cual le permite interactuar con los recursos del sistema y el hardware, pueden incluir acceso a archivos, impresión de información en pantalla, gestión de memoria, gestión de procesos, etc.

Cuando un programa necesita un servicio del SO este hace una llamada a servicios del sistema utilizando una interfaz específica, esta es recibida por el CPU el cual la envía al SO que es el que se encarga de ejecutar el servicio solicitado y luego envía una respuesta al programa que hizo la llamada.

Este tipo de llamadas usan una instrucción especial del CPU que causa que el procesador transfiera el control a un código privilegiado (generalmente es el núcleo) el cual es previamente especificado y encargado de permitir al código privilegiado especificar donde va a ser conectado, así como el estado del procesador.

Existen diversos tipos de llamadas por ejemplo:

*  Open(): Abrir un archivo.
*  Read(): Leer los datos del archivo.
*  Write(): Para escribir datos en el archivo.
*  Fork(): Para crear un proceso hijo.
*  Execve(): Para ejecutar un programa en el sitema.

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/img5.png?w=292&h=284)

## 1.6 Modos de direccionamiento

Existen diferentes métodos para especificar la ubicación de un dato o dirección en la memoria y cada una de ellas tiene su propia manera de asignar direcciones a los datos en la memoria.

Algunos de los métodos más comunes son:

* Direccionamiento directo: Asigna un dirección única y fija a cada posición de memoria. Solo se puede acceder a la posición mediante su dirección.
* Direccionamiento indirecto: Permite que una dirección apunte a otra dirección de la memoria, en lugar de a los datos.
* Direccionamiento relativo: Una dirección es definida en relación a la dirección actual del procesador.
* Direccionamiento absoluto: Utiliza una dirección fija para acceder a un dato.
* Direccionamiento virtual: El sistema operativo asigna direcciones virtuales a los programas, en lugar de direcciones físicas en la memoria.


## 1.7 Proceso de ensamblado y ligado

**Ensamblado:** Es el proceso de la traducción del código fuente a un código objeto, el cual contendrá instrucciones en lenguaje máquina y direcciones simbólicas, aunque este código no estará listo para ejecutarse. Los tipos de ensamblado incluyen:

Ensamblado de bajo nivel: Trata directamente con el código máquina, es más rápido y eficiente pero requiere de un mayor conocimiento y habilidad técnicas para ser usados.
Ensamblador de nivel medio: Utiliza una sintaxis más cercana al lenguaje de programación de alto nivel, lo cual nos permite escribir una sintaxis más fácil de leer y comprender.
Ensamblado de alto nivel: Proporciona una sintaxis mucho más fácil de entender y escribir, lo que los hace más accesibles a quienes no tienen conocimientos sobre la arquitectura de la computadora.

**Ligado(Linker):** Este proceso toma múltiples archivos y los combina en un solo archivo ejecutable. Durante este proceso se resuelven direcciones de memoria  y se incluyen bibliotecas para la ejecución del archivo. Existen 2 tipos de ligadores:

* Ligadores estáticos: Son los encargados de crear un archivo ejecutable independiente que contengan todas las secciones y recursos necesarios para su ejecución.
* Ligadores dinámicos: Son los encargados de crear un archivo el cual dependerá de bibliotecas externas para su ejecución. Contiene las direcciones de las bibliotecas requeridas, pero no las incluye directamente.

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/img6.jpg?w=640)

## 1.8 Desplegado de mensajes en el monitor

Para poder desplegar los mensajes en lenguaje ensamblador es preciso conocer primero la estructura del lenguaje ensamblador, la cual es:

* Palabras reservadas: Identificadores reservados y predefinidos que tienen un significado especial y no se pueden utilizar como identificadores en sus programas.
* Identificadores: nombre que se le da a algunos elementos del programa.
* Operación.
* Operando.

Todos los gráficos y el texto que se muestran en el monitor se escriben en la RAM de visualización de video, para después enviarlos al monitor mediante el controlador de video.

![](https://static.wixstatic.com/media/426554_5a26356a008f42959d90243ed4191936.jpg/v1/fill/w_728,h_457,al_c,q_80,usm_0.66_1.00_0.01,enc_auto/426554_5a26356a008f42959d90243ed4191936.jpg)