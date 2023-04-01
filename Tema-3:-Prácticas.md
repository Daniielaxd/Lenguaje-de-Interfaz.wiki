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