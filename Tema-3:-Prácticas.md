# Práctica No. 1 - Operación lógica AND

## Resumen

En esta práctica, se busca aprender y aplicar el uso de operaciones lógicas en ensamblador para resolver problemas simples. Se va a realizar una operación lógica AND entre dos valores y se mostrará el resultado convertido a su representación ASCII. Posteriormente, se imprimirá la cadena "El resultado es:" seguida del valor del resultado en la pantalla.

## Objetivo

Aprender y poner en práctica la realización de operaciones lógicas en ensamblador para resolver pequeñas problemas o situaciones que se presenten. La habilidad para entender y aplicar operaciones lógicas es importante en la programación de bajo nivel y puede ayudar a solucionar diversos problemas de manera eficiente.
## Introducción

Este código es un programa en lenguaje ensamblador que lleva a cabo una operación lógica y muestra el resultado en pantalla. Aunque el lenguaje ensamblador puede parecer complejo, el código es en realidad simple y está compuesto por diferentes secciones que establecen variables y constantes, y una sección principal donde se realiza la operación y se muestra el resultado.

## Metodología

### Código
![image](https://user-images.githubusercontent.com/80478340/229268231-ff8fb078-d628-432d-8db7-7d99f29ae1e7.png)

![image](https://user-images.githubusercontent.com/80478340/229268321-e779de06-e982-4d68-8aea-785740a3aaf3.png)

Este programa escrito en ensamblador realiza una operación lógica AND entre los valores 2 y 1, y posteriormente imprime el resultado por pantalla. Para ello, se utilizan tres secciones distintas.

* La sección .data se encarga de definir variables y constantes. En este caso se define la cadena de caracteres "El resultado es: " con el nombre msg y se le asigna el valor hexadecimal 0x0A (salto de línea) y 0x0D (retorno de carro) para darle formato. También se define la longitud de la cadena msg en la variable lonmsg utilizando la directiva equ.

* La sección .bss se utiliza para definir variables no inicializadas. En este caso se define la variable resultado como un byte reservado para almacenar el resultado de la operación AND.

* La sección .text es donde se encuentra el código principal del programa. La directiva global _start indica el punto de inicio del programa.

* En la primera parte del código, se cargan los valores 2 y 1 en los registros al y bl respectivamente. Luego, se realiza la operación AND entre ambos valores con la instrucción and al, bl.

* A continuación, se agrega el valor ASCII del carácter '0' al registro al y se almacena el resultado en la variable resultado.

* Para imprimir la cadena msg por pantalla, se utiliza la interrupción 0x80 del sistema operativo con las instrucciones mov eax, 4, mov ebx, 1, mov ecx, msg y mov edx, lonmsg.

* Finalmente, se utiliza nuevamente la interrupción 0x80 para imprimir el valor almacenado en la variable resultado por pantalla con instrucciones similares a las anteriores.
## Resultados
![image](https://user-images.githubusercontent.com/80478340/229268182-896ce519-c8e6-41c2-82e8-86bb1fb57e91.png)

## Análisis

La obtención del resultado fue fácil y sin complicaciones. Esto demuestra que los conocimientos adquiridos hasta ahora son de gran utilidad para comprender mejor los problemas que puedan surgir en el futuro.

## Conclusiones

En conclusión,el código mostrado es una muestra simple de cómo se puede programar en ensamblador para llevar a cabo una operación lógica y visualizar su resultado en la pantalla. Es una práctica fácil de entender y aplicar sin necesidad de un análisis exhaustivo para obtener el resultado deseado.

# Práctica No. 2 - Operación lógica OR

## Resumen

El programa efectúa una operación OR lógica entre dos valores, luego convierte el resultado a su correspondiente representación ASCII y lo presenta en la pantalla, junto con una cadena de caracteres que lo acompaña.

## Objetivo

El objetivo de este aprendizaje es comprender cómo funcionan las operaciones lógicas y aplicar ese conocimiento para resolver pequeños problemas utilizando el lenguaje de programación ensamblador. Esto nos permitirá mejorar nuestras habilidades en la resolución de problemas y nos dará una mejor comprensión de cómo funcionan las computadoras a nivel de bajo nivel.

## Introducción

Este código es capaz de realizar una operación lógica OR entre dos valores y mostrar el resultado por pantalla. Además, utiliza diferentes secciones para definir variables y constantes necesarias para su correcto funcionamiento. Para lograrlo, el programa aplica los conocimientos básicos adquiridos a lo largo del curso de ensamblador y los aplica de manera efectiva. En resumen, el programa es una muestra de cómo aplicar los conocimientos adquiridos para resolver problemas de manera efectiva.

## Metodología

### Código
![image](https://user-images.githubusercontent.com/80478340/229268460-1cabaf21-6da9-4ae3-b556-37e9cee98855.png)

![image](https://user-images.githubusercontent.com/80478340/229268472-b67655df-1ca7-4926-ada8-0c592b489ae4.png)

* En la sección .data se define una cadena de caracteres que será mostrada en la pantalla, seguida de dos caracteres especiales que indican un salto de línea y un retorno de carro. La directiva "equ" se utiliza para definir la longitud de la cadena de caracteres en memoria.
* En la sección .bss se reserva un byte de memoria para almacenar el resultado de la operación. La directiva "resb" se utiliza para reservar una cantidad de bytes y se establece una etiqueta para referirse a esa posición de memoria en el código.
* El código principal del programa se encuentra en la sección .text y comienza con la etiqueta "_start", la cual se marca como global para indicar que es la entrada principal del programa.
* El programa realiza una operación lógica OR entre los valores 2 y 1 utilizando las instrucciones "mov" y "or".
* Luego, el resultado de la operación se convierte a su representación ASCII sumando el valor 48 al registro "al", y se almacena en la posición de memoria reservada en la sección .bss utilizando la instrucción "mov".
* Se utiliza la interrupción del sistema operativo para imprimir la cadena de caracteres y el valor almacenado en la variable resultado por pantalla. Esto se hace mediante la carga de los registros necesarios para realizar la interrupción del sistema operativo correspondiente.
* Finalmente, el programa termina con la interrupción del sistema operativo para salir del programa, cargando los registros necesarios y realizando la interrupción correspondiente para finalizar la ejecución del programa.

## Resultados

![image](https://user-images.githubusercontent.com/80478340/229268624-49386c54-bb7b-4574-b2b3-c6bf6ee4f4ba.png)

## Análisis

Al igual que en el código previo, esta práctica es muy fácil de resolver. Por lo tanto, no se necesita mucha comprensión para deducir el resultado al final de la práctica.

## Conclusiones

A través de estas prácticas sencillas se puede aprender cómo utilizar las operaciones lógicas en lenguaje ensamblador y aplicarlas en la solución de problemas básicos. De esta manera, se pueden adquirir los conocimientos necesarios para resolver problemas más complejos en el futuro.

# Práctica No. 3 - Par o impar

## Resumen

Este documento describe una práctica que consiste en crear un pequeño programa en lenguaje ensamblador que verifica si un número es par o impar y muestra el resultado utilizando interrupciones del sistema operativo. El programa utiliza la operación lógica AND para verificar si el número es par o impar y salta a diferentes etiquetas según el resultado obtenido.

## Objetivo

El objetivo de la práctica es aplicar conocimientos de saltos condicionales y de operaciones lógicas para resolver una pequeña problemática. Las operaciones lógicas son aquellas que trabajan con valores booleanos o bits individuales de un número.

## Introducción

En el lenguaje ensamblador, las operaciones lógicas son aquellas que operan con valores booleanos, representados por los dígitos 0 y 1, o con bits individuales de un número. Estas operaciones nos permiten resolver problemas que involucren la determinación de si un número es par o impar, y así imprimir un mensaje que indique el resultado correspondiente.

## Metodología

### Código

![image](https://user-images.githubusercontent.com/80478340/229268964-247c87d8-5813-431f-a55d-561d97ed3d68.png)

![image](https://user-images.githubusercontent.com/80478340/229269020-5c4799c3-fac0-438b-87b1-12161f70fa30.png)


* El programa comienza definiendo dos cadenas de caracteres, una para indicar que el número es par y otra para indicar que es impar. 
* Luego, se definen dos constantes que representan la longitud de cada cadena.
* El programa utiliza la operación lógica AND para verificar si el número en al es par o impar, estableciendo la bandera de cero en 1 si es par y en 0 si es impar. 
* A continuación, el programa utiliza la instrucción jz (jump if zero) para saltar a la etiqueta correspondiente.
* En la etiqueta "espar", el programa muestra la cadena de caracteres "Es par" utilizando interrupciones del sistema operativo. 
* Luego, salta a la etiqueta "salir". En la etiqueta "salir", el programa utiliza interrupciones del sistema operativo para salir del programa.

## Resultados

![image](https://user-images.githubusercontent.com/80478340/229268907-61296d2a-cb81-4824-9914-0033cf7e20e9.png)

## Análisis

esta práctica ha permitido aplicar conocimientos previos sobre operaciones lógicas y saltos condicionales en lenguaje ensamblador para resolver una pequeña problemática. Al utilizar estos conceptos de manera práctica, se ha logrado determinar si un número es par o impar y mostrar el resultado por pantalla. Esto demuestra cómo el lenguaje ensamblador puede ser utilizado para resolver problemas específicos y cómo las operaciones lógicas y los saltos condicionales pueden ser herramientas útiles en el proceso.

## Conclusiones

En conclusión, esta práctica es un buen ejemplo de cómo utilizar las operaciones lógicas y saltos condicionales en lenguaje ensamblador para resolver problemas específicos. En este caso, se utilizó la operación lógica AND para determinar si un número es par o impar y luego se usaron saltos condicionales para dirigir el flujo del programa a diferentes etiquetas según el resultado obtenido. Es importante comprender la utilidad de estas técnicas en la programación de bajo nivel y cómo se pueden aplicar en diferentes contextos para resolver problemas específicos.

# Práctica No. 4 - If

## Resumen
Este código es un programa que compara dos números y muestra un resultado en la consola. El programa utiliza las instrucciones básicas de ensamblador, como mov, cmp, jz, jnz y la interrupción 0x80, para realizar estas operaciones.

## Objetivo
El objetivo de este tema es entender y utilizar las estructuras de control en el lenguaje ensamblador de una manera similar a como se hace en otros lenguajes de programación. Para lograr este objetivo, se explicarán los conceptos fundamentales de las estructuras de control y su sintaxis en ensamblador. Además, se mostrarán ejemplos de programas sencillos que utilizan estas estructuras para que los usuarios puedan aplicarlos en sus propios programas. La finalidad es que los usuarios comprendan y se sientan cómodos trabajando con las estructuras de control en ensamblador, lo que les permitirá crear programas más eficientes y complejos en este lenguaje.

## Introducción
Para lograr el objetivo propuesto, se utilizará una metodología basada en la explicación teórica y la práctica mediante ejemplos. En primer lugar, se explicará el concepto de la estructura de control "IF" en el lenguaje ensamblador, sus diferentes variantes y cómo se utilizan en la programación. Luego, se presentarán ejemplos sencillos de programas que utilizan esta estructura para que los usuarios puedan entender su funcionamiento y aplicarlos en sus propios programas. En cada ejemplo se explicará detalladamente cómo funciona el código y qué resultado se espera obtener. Finalmente, se ofrecerán recomendaciones y buenas prácticas para utilizar eficientemente la estructura "IF" en el lenguaje ensamblador. Se espera que esta metodología permita a los usuarios comprender de manera clara y sencilla la estructura de control "IF" en el lenguaje ensamblador y puedan utilizarla de manera efectiva en sus propios programas.

## Metodología

![image](https://user-images.githubusercontent.com/80478340/233765842-617670b8-fd1b-4422-8928-f4a18df1e5e3.png)

![image](https://user-images.githubusercontent.com/80478340/233765853-ea53d458-fd25-4e16-ab2f-787f5173ba18.png)

A continuación se presenta el análisis línea por línea del código:

* Las primeras dos líneas definen una sección de datos no inicializados llamada ".bss" y una variable llamada "resultado", la cual es de un byte de tamaño para almacenar el resultado de la comparación.
* Las siguientes líneas establecen la sección de texto y declaran la etiqueta "_start" como el punto de entrada del programa.
* Las instrucciones "mov eax, 5" y "mov ebx, 9" mueven los valores 5 y 9 a las variables "eax" y "ebx", respectivamente.
* La línea "cmp eax, 6" compara el valor de "eax" con el valor 6.
* Si "eax" es igual a 6, se salta a la etiqueta "funcionif" mediante la instrucción "jz funcionif". Si "eax" no es igual a 6, se salta a la etiqueta "funcionelse" mediante la instrucción "jnz funcionelse".
* La etiqueta "funcionif" establece el valor 1 en la variable "ebx".
* La etiqueta "funcionelse" establece el valor 0 en la variable "ebx".
* La etiqueta "salir" agrega 48 al valor de "ebx" (para convertirlo en el código ASCII correspondiente al número) y luego mueve el valor de "ebx" a la variable "resultado".
* Las siguientes líneas utilizan la llamada al sistema "int 0x80" para imprimir el valor de la variable "resultado" en la consola. En primer lugar, se mueven los valores 4 y 1 a "eax" y "ebx", respectivamente, lo que indica que el sistema operativo debe escribir en la consola. A continuación, se mueve el valor de "resultado" a "ecx" y el valor 1 a "edx", lo que indica la longitud de los datos a escribir y que solo se escribirá 1 byte.
* Por último, se utiliza la llamada al sistema "int 0x80" nuevamente para salir del programa. En este caso, "eax" se establece en 1 para indicar que el programa se está cerrando, y "ebx" se establece en 0 para indicar que no se produjo ningún error.

## Resultados
![image](https://user-images.githubusercontent.com/80478340/233766074-59e92e35-1485-4bc6-967d-d4dfc06c5bb1.png)

## Análisis
La aplicación de los conocimientos para solucionar este pequeño problema fue bastante fácil, y se logró alcanzar el objetivo deseado con éxito, obteniendo los resultados esperados de manera satisfactoria.

## Conclusiones
Este código muestra cómo se pueden usar las instrucciones básicas de ensamblador para realizar operaciones matemáticas simples y utilizar las "estructuras de control" en este lenguaje. Aunque es un programa sencillo, es un buen ejemplo de cómo se pueden utilizar las herramientas de programación de bajo nivel para realizar tareas específicas y cómo estas habilidades pueden ser aplicadas en la programación de aplicaciones de sistemas operativos de bajo nivel.

# Práctica No. 5 - For

## Resumen
El código dado utiliza un bucle "for" para hacer cálculos matemáticos y después mostrar el resultado en la pantalla. El programa usa varias instrucciones como mov, and, sub y add, además de llamadas al sistema, para llevar a cabo estas operaciones y finalmente obtener una suma.

Objetivo
Conocer y aplicar las estructuras de control en lenguaje ensamblador de manera similar a como sucedería en otros lenguajes de programación.

## Introducción
La estructura de control "For" en lenguaje ensamblador permite repetir un bloque de código un número específico de veces. La estructura se compone de tres partes: la inicialización, la condición y la actualización.

La inicialización establece el valor inicial de una variable de control que se utilizará para contar el número de iteraciones del bucle. La condición establece la condición que se evaluará en cada iteración para decidir si se debe continuar con la repetición del bucle o no. La actualización actualiza el valor de la variable de control en cada iteración.

## Metodología

![image](https://user-images.githubusercontent.com/80478340/233766643-206f3a80-1335-4c18-9340-2cd93945b73c.png)

![image](https://user-images.githubusercontent.com/80478340/233766657-9baa9519-95b4-42b0-b576-40b285f67c64.png)


El siguiente esquema muestra el proceso que sigue el código:

* El programa declara la variable "resultado" en la sección de datos.
* La etiqueta "_start" se establece como el punto de entrada del programa en la sección de texto.
* El valor 3 se mueve a la variable "ecx", mientras que los valores 0 y 3 se mueven a las variables "eax" y "ebx", respectivamente.
* El programa ingresa a un bucle "for" que realiza varias operaciones aritméticas con los valores de "ecx" y "ebx". Esto con la finalidad de sumar solamente los números impares (1 y 3).
* El bucle verifica si "ecx" y "ebx" tienen algún bit en común utilizando la operación "and". Si es así, se resta 2 de "ebx".
* Luego, el valor de "ecx" se agrega a "eax", y la instrucción "loop" se utiliza para repetir el bucle hasta que "ecx" sea cero.
* Después de salir del bucle, el valor ASCII correspondiente a "eax" se agrega a la variable "resultado", y se imprime en la consola utilizando la llamada al sistema "int 0x80".
* Finalmente, el programa sale mediante otra llamada al sistema "int 0x80".

## Resultados
![image](https://user-images.githubusercontent.com/80478340/233766616-4494ab28-b1f6-41d4-bf14-b1673e9299db.png)

## Análisis
Conocer más acerca de este tema resulta sencillo en la teoría y en la práctica, por lo que, los resultados esperados y obtenidos fueron exitosos.

## Conclusiones
En resumen, el código utiliza estructuras de control como el bucle for y operaciones aritméticas para realizar tareas específicas de manera eficiente. Aunque puede ser complejo para los programadores que no estén familiarizados con el lenguaje ensamblador, es útil para aplicaciones de bajo nivel y alto rendimiento debido a su capacidad de controlar directamente el hardware y la memoria del sistema. Con los conocimientos actuales, se puede comprender este tema sin dificultades significativas.

# Práctica No. 6 - Procedimiento

## Resumen

En este ejercicio se explorará el comportamiento de los procedimientos en lenguaje ensamblador mediante la impresión de un mensaje, con el fin de observar su impacto en el flujo de ejecución del programa y cómo pueden ser útiles para la reutilización de código o para evitar la repetición innecesaria de código.

## Objetivo
Entender cómo funcionan los procedimientos en NASM y utilizarlos para solucionar un problema específico.

## Introducción
Los procedimientos son fragmentos de código que tienen la capacidad de ejecutar una tarea específica y se emplean para organizar programas de mayor envergadura en secciones más manejables y reutilizables. Son beneficiosos para crear programas más modulares y fáciles de mantener, ya que pueden ser definidos una sola vez y empleados en distintas secciones del programa. De igual forma, los procedimientos hacen que el código sea más legible, puesto que los bloques de código repetitivos pueden ser incluidos en procedimientos con nombres descriptivos.

## Metodología

![image](https://user-images.githubusercontent.com/80478340/235284873-024be1a4-8f12-46a1-9de0-e87934df5d5f.png)
![image](https://user-images.githubusercontent.com/80478340/235284887-e0f9bce2-e0e1-4f19-81f7-edbab1759cf3.png)

* En la sección .data del código, se definen dos mensajes (msg1 y msg2) que contienen caracteres especiales de nueva línea y retorno de carro, y se finalizan con un byte nulo para indicar su final. 
* La longitud de cada mensaje se calcula usando la directiva equ y la etiqueta $, que representa la dirección actual en la que se encuentra el ensamblador.
* En la sección .text, se define la etiqueta "imprime", que utiliza la llamada al sistema write para imprimir el mensaje en la consola, mediante la interrupción 0x80 del kernel de Linux. La instrucción "ret" se utiliza para regresar el control al llamador después de la ejecución del bloque de código.
* En la etiqueta _start, se carga la dirección del mensaje msg1 en el registro ecx y su longitud en edx. Luego, se llama a la etiqueta imprime para imprimir el mensaje msg1 en la consola. Después, se carga el valor 1 en el registro eax para indicar la llamada al sistema exit, se carga el valor 0 en el registro ebx y se realiza una interrupción 0x80 para finalizar el programa.

## Resultados
![image](https://user-images.githubusercontent.com/80478340/235284937-17b0e70e-0753-4be7-bfae-66efb60b06cc.png)

## Análisis
El resultado final obtenido fue el esperado, logrando imprimir un mensaje en la consola y demostrando el uso y funcionamiento de los procedimientos en NASM. La sección .data se utilizó para definir los mensajes con caracteres especiales y la sección .text se utilizó para definir la etiqueta "imprime" que imprime los mensajes en la consola. La etiqueta _start se utilizó para cargar la dirección y longitud del mensaje en los registros, llamar a la etiqueta "imprime" y finalizar el programa.

## Conclusiones
El uso de procedimientos ofrece múltiples ventajas, incluyendo modularidad, legibilidad y reutilización del código. Los procedimientos permiten encapsular bloques de código repetitivos en una única función con un nombre descriptivo, lo que hace que el código sea más legible y fácil de mantener. Además, los procedimientos pueden ser definidos una sola vez y reutilizados en diferentes partes del programa, lo que ahorra tiempo y esfuerzo en la programación. En conclusión, el uso de procedimientos es fundamental para desarrollar programas eficientes y escalables en NASM.

# Práctica No. 7 - Macro

## Resumen
En esta práctica se utilizó el lenguaje de ensamblador NASM para imprimir mensajes en la consola utilizando las llamadas al sistema proporcionadas por el sistema operativo. Además, se utilizó una macro definida por el usuario para simplificar la impresión de mensajes en la consola.

## Objetivo
Conocer y aplicar los Macros en NASM facilitando la impresión de mensajes.

## Introducción
Los macros son una característica importante en la programación en ensamblador que permiten la definición de código reutilizable. En esta práctica, se demostró cómo utilizar una macro definida por el usuario para simplificar la impresión de mensajes en la consola. El uso de macros puede hacer que el código sea más legible y fácil de mantener, ya que encapsula el código repetitivo en una única función con un nombre descriptivo. En conclusión, el uso de macros es fundamental para desarrollar programas eficientes y escalables en NASM.

## Metodología

![image](https://user-images.githubusercontent.com/80478340/235284841-c677ecd5-fa2e-44f2-859a-a0cbde8e8a33.png)
![image](https://user-images.githubusercontent.com/80478340/235284848-73beb0a5-f1be-4c98-909a-326ff318b020.png)

* En la sección .data se definieron dos mensajes: msg1 y msg2. Luego se definió una macro "imprime" que utiliza la llamada al sistema write para imprimir los mensajes en la consola. La macro toma dos argumentos: la dirección del mensaje y la longitud del mensaje.
* En la sección .text se llamó a la macro "imprime" dos veces para imprimir los mensajes msg1 y msg2 en la consola.
* La macro "imprime" simplificó la impresión de mensajes en la consola al encapsular el código repetitivo en una única función con un nombre descriptivo. Esto hace que el código sea más legible y fácil de mantener.
* El análisis del código y los resultados son correctos y muestran el uso de macros en NASM para simplificar la escritura de código y aumentar su legibilidad y mantenibilidad. 
* Además, se observa el uso de la llamada al sistema write para imprimir mensajes en la consola y la definición de mensajes y longitudes en la sección .data. 
* El uso de los códigos ASCII para indicar el salto de línea y retorno de carro es una buena práctica en programación en ensamblador. En resumen, el código y los resultados cumplen con el objetivo de la práctica y demuestran el uso de macros en NASM.

## Resultados
![image](https://user-images.githubusercontent.com/80478340/235284808-fbf032c8-fb75-4bff-a6fd-273f457d3e1c.png)

## Análisis
Los resultados fueron satisfactorios y se da cumplimiento al objetivo de la práctica.

## Conclusiones
El uso de macros puede mejorar significativamente la eficiencia y la legibilidad del código en ensamblador, especialmente cuando se trata de tareas repetitivas como la impresión de mensajes en la consola. Además, el uso de macros puede facilitar la reutilización del código y la mantenibilidad del mismo. Es importante tener en cuenta que el uso adecuado de macros requiere una planificación cuidadosa y una comprensión clara de las características y limitaciones de las mismas.