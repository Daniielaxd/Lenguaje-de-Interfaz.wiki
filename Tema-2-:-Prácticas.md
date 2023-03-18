# Práctica 1 - Medio sumador en Minecraft

## Resumen
Se realizo la elaboración de una compuerta lógica donde se aplicaron los conocimientos básicos de las compuertas lógicas, las cuales se elaboraron en Minecraft, demostrando por medio de un video juego, el funcionamiento y resultados finales.

## Objetivo
Conocer el funcionamiento de las compuertas lógicas para poder desarrollar un Medio Sumador dentro de Minecraft. Se desarrollará por completo el mecanismo de la compuerta lógica de cada una, para poder poner a prueba el conocimiento adquirido sobre el tema.

## Introducción

A continuación se explicará el funcionamiento del Medio Sumador por medio de un ejemplo realizado dentro de un videojuego, utilizando los conocimientos vistos sobre las compuertas lógicas, haciendo uso de las compuertas AND, NOT y OR, por lo que se implementara y comprobara el funcionamiento del Sumador.

## Metodología

[VideoMedioSumador](https://youtu.be/rGAIulW85x0)

Un medio sumador es un circuito lógico digital que realiza la suma binaria de dos bits. Este circuito consta de dos entradas (A y B) y dos salidas (S y C). La salida S corresponde al resultado de la suma de los dos bits de entrada, mientras que la salida C representa el acarreo generado por la suma de los dos bits de entrada.

Se han han elaborado compuertas lógicas las cuales conformaran el medio sumador. Este estara conformado por:

* 2 puertas NO.
* 3 puertas Y.
* 1 compuerta OR.

Con la ayuda de 2 palancas estaremos activando el mecanismo del medio sumador y mostrara los resultados de 'sum' y 'carry'. 

Por ejemplo:
Si activamos la palanca B, la compuerta **NOT ** invertirá la señal convirtiendo el 1 en un 0 y viceversa. 
Posterior mente la compuerta  AND, deberá recibir ambas señales de entrada en 1 para que su salida también sea 1. 
En la compuerta OR, su salida será de 1 siempre y cuando al menos una de sus entradas sea 1.

Cuando las entradas son 0, tanto S como C serán 0. Si ambas entradas son 1, S será 0 y C será 1. Pero si una de las entradas es 0 y el otro es 1, S será 1 y C será 0.

En la referencia de esta práctica se encontrara el enlace del vídeo de YouTube donde se mostrara el funcionamiento del Sumador.

## Resultados

El resultado de la elaboración de esta práctica fue satisfactorio, puesto que se pudo completar el mecanismo con cada una de las compuertas que conforman el Medio Sumador. A continuación se adjunta una imagen del mecanismo del medio sumador:

![image](https://user-images.githubusercontent.com/80478340/221344745-e8371e09-7f22-4171-bfb7-44dd765653e6.png)

![image](https://user-images.githubusercontent.com/80478340/221345100-82f867a3-f1f3-4d01-b007-8fa9806c59ed.png)

![image](https://user-images.githubusercontent.com/80478340/221345118-3f694f39-f08f-482e-9825-b969565827cc.png)


## Análisis
La práctica se realizada y desarrollada con éxito,se puedo confirmar que la tabla de verdad del Medio Sumador y los mecanismo del mismo son correctos, por lo que se confirma que funcionan correctamente. 

## Conclusiones
La elaboración y desarrollo de este tipo de  prácticas relacionadas con videojuegos es un método innovador, ya que de esta manera es posible comprender de una manera mas rápida y simple algunos temas. 

## Referencias


# Práctica 2 - Hola Mundo

## Resumen

En la presente práctica se realizara y analizara de manera mas completa los pasos necesarios para imprimir un “Hola Mundo”. Durante esta práctica, se usaran instrucciones básicas de ensamblado, interrupciones, definiciones de secciones y la ejecución del programa.

## Objetivo

Aprender y desarrollar de manera sencilla un “Hola Mundo” así mismo también  el aprender cómo funcionan los registros y su uso correcto.

## Introducción
  
A continuación se analizará de manera detallada el código del programa para comprender de una manera mas fácil el uso de registros, así como también  imprimirá un mensaje de texto con el mensaje de “Hola Mundo”.

## Metodología

![image](https://user-images.githubusercontent.com/80478340/221340520-16c60eb0-6d56-4c8a-89a1-7bd761b62d47.png)

* **sección .data**
Se define las variables y constantes después de esta linea.

* **sección .text**
Se encuentra el código principal después de esta linea y se indican las instrucciones que se van a realizar paso por paso.

* **global_start**
Empieza a correr el programa .

* **mov edx, 13**
Se indica la longitud de nuestro mensaje que se va a imprimir.

* **mov ecx, mensaje** 
Se encarga de pasar el mensaje de la función.

* **mov ebx, 1**
Indica el mensaje que se va a mandar imprimir.

* **mov eax, 4** 
Se le indica al procesador que habrá una entrada de datos la cual se guardara en la terminal.

* **int 0x80**
Se utiliza para indicar que se va a imprimir el mensaje de consola.

* **mov eax, 1** 
Se utiliza para comprobar si existen errores o no.

* **int 0x80**
Se utiliza para terminar el programa.

## Resultados
Se obtiene como impresión en la consola en mensaje de “Hola Mundo”.

![image](https://user-images.githubusercontent.com/80478340/221341339-a37fd5c8-90b3-4976-a12f-3553bbd861ae.png)

## Análisis 
Los resultados de esta practica fueron los esperados, ya que concluyó de buena manera y se presento el resultado esperado en primera instancia.

## Conclusiones
Esta práctica nos permite conocer mucho mejor el funcionamiento del lenguaje ensamblado y su estructura.


# Práctica 3 - Suma en Ensamblador

## Resumen

En esta practica se realiza la elaboración de la suma de dos números en lenguaje ensamblado haciendo uso de la instrucción ' add ' que nos permitirá obtener el resultado de dicha suma.

## Objetivo

Obtener el resultado de la suma de dos números enteros y mostrar el resultado en consola. 

## Introducción

En esta práctica utilizaremos las operaciones que se pueden utilizar en lenguaje ensamblado, en este ocasión, realizaremos la suma de dos números y obtendremos el resultado, el cual será impreso en la salida de consola del sistema.

## Metodología
![image](https://user-images.githubusercontent.com/80478340/221341709-063d63ec-441f-40bf-80f5-4d54335ebe37.png)

* **sección .data**
Se define las variables y constantes después de esta linea.

* **sección .text**
Se encuentra el código principal después de esta linea y se indican las instrucciones que se van a realizar paso por paso.

* **global_start**
Empieza a correr el programa.

* **mov eax** 
Se le indica al procesador que habrá una entrada de datos la cual se guardara en la terminal.

* **mov ebx**
Indica el mensaje que se va a mandar imprimir.

* **sub eax,ebx**
Suma el valor de ambos datos en eax.

* **mov [resultados],eax**
Los [] sirve para cambiar el registro en las variable señalada

* **mov edx**
Imprime el numero de bytes

* **int 0x80**
Se utiliza para indicar que se va a imprimir el mensaje de consola.

* **mov eax, 1** 
Se utiliza para comprobar si existen errores o no.

* **int 0x80**
Se utiliza para terminar el programa.

## Resultados
Se obtiene como impresión en la consola en mensaje el producto de la sumar dos números enteros. En esta ocasión es el numero 5. 

![image](https://user-images.githubusercontent.com/80478340/221341846-0f974bdb-bceb-4ad0-b800-47ecad15900b.png)

## Análisis 
Los resultados de esta practica fueron los esperados, ya que concluyó de buena manera y se presento el resultado esperado en primera instancia.

## Conclusiones
Es un programa muy sencillo y fácil de realizar, aunque un poco complicado a la vez ya que su complejidad radica en tener que convertir el resultado a su representación en ASCII.

# Práctica 4 - Resta en Ensamblador

## Resumen
En esta practica se realizará la operación de una resta entre dos números enteros y su resultado será impreso en la consola del sistema.

## Objetivo
Conocer el uso de la instrucción 'sub' por medio de un ejercicio, poniendo en práctica su ejecución y uso.

## Introducción
En esta práctica utilizaremos las operaciones que se pueden utilizar en lenguaje ensamblado, en este ocasión, realizaremos la resta de dos números y obtendremos el resultado, el cual será impreso en la salida de consola del sistema.

## Metodología 

![image](https://user-images.githubusercontent.com/80478340/221342885-023fe6f1-8540-4a65-baa3-ccd7f574d4d9.png)

**sub**

Se utiliza para restaurar un valor de otro en una operación aritmética. Su uso es similar a la instrucción 'add' vista anteriormente en la práctica pasada.

* **sección .data**
Se define las variables y constantes después de esta linea.

* **sección .text**
Se encuentra el código principal después de esta linea y se indican las instrucciones que se van a realizar paso por paso.

* **global_start**
Empieza a correr el programa.

* **mov eax** 
Se le indica al procesador que habrá una entrada de datos la cual se guardara en la terminal.

* **mov ebx**
Indica el mensaje que se va a mandar imprimir.

* **sub eax,ebx**
Resta el valor de ambos datos en eax.

* **mov [resultados],eax**
Los [] sirve para cambiar el registro en las variable señalada

* **mov edx**
Imprime el numero de bytes

* **int 0x80**
Se utiliza para indicar que se va a imprimir el mensaje de consola.

* **mov eax, 1** 
Se utiliza para comprobar si existen errores o no.

* **int 0x80**
Se utiliza para terminar el programa.

## Resultados
Los resultados son los esperamos después de restar el número 1 al número 8, obteniendo como resultado el valor de 7, como se puede ver a continuación:

![image](https://user-images.githubusercontent.com/80478340/221342574-053a6fad-1f3f-47dd-a0ef-84f68bd03993.png)

## Análisis 
Los resultados de esta practica fueron los esperados, ya que concluyó de buena manera y se presento el resultado esperado en primera instancia.

## Conclusiones
Es un programa muy sencillo y fácil de realizar, aunque un poco complicado a la vez ya que su complejidad radica en tener que convertir el resultado a su representación en ASCII.

# Práctica 5 - Multiplicación

## Resumen
En esta practica se realiza la multiplicación entre dos números, obteniendo de esta forma el resultado en la consola. Es un programa similar a las prácticas de suma y resta.

## Objetivo
Comprender como obtener el resultado de una multiplicación entre dos números, así como también saber un poco el funcionamiento de la palabra ' mul ' y sus características.

## Introducción
Al igual que en nuestras prácticas pasadas, se realizará la elaboración de un código donde se multiplicaran dos números y se obtendrá el resultado de dicha multiplicación.

## Metodología 
![image](https://user-images.githubusercontent.com/80478340/221343199-da9ec78f-30b8-4370-8909-84356de6d1b5.png)

**mul** 
Se utiliza para realizar la multiplicación de dos números enteros sin signo. 

* **sección .bss**
Se define las variables y constantes después de esta linea.

* **sección .text**
Se encuentra el código principal después de esta linea y se indican las instrucciones que se van a realizar paso por paso.

* **global_start**
Empieza a correr el programa.

* **mov ax** 
Se almacena el valor de 3 en ax.

* **mov cx**
Se almacena el valor de 2 en cx.

* **mul cx**
Indica que se realizara la multiplicación de ax y cx.

* **add ax 48**
Convierte el resultado de la multiplicación a representación en ASCII..

* **mov ecx**
Imprime el numero de bytes

* **int 0x80**
Se utiliza para indicar que se va a imprimir el mensaje de consola.

* **mov eax, 1** 
Se utiliza para comprobar si existen errores o no.

* **int 0x80**
Se utiliza para terminar el programa.

## Resultados
Se obtuvo el resultado de la multiplicación dos números entre sí, dicho resultado es el mostrado en la imagen siguiente:

![image](https://user-images.githubusercontent.com/80478340/221343792-e6917109-1423-42de-a153-2d365c4d2713.png)

## Análisis 
Los resultados de esta practica fueron los esperados, ya que concluyó de buena manera y se presento el resultado esperado en primera instancia.

## Conclusiones
Es un programa muy sencillo y fácil de realizar, aunque un poco complicado a la vez ya que su complejidad radica en tener que convertir el resultado a su representación en ASCII.

# Práctica 6 - División en Ensamblador

## Resumen
La práctica consiste en dividir dos números y mostrar su resultado, teniendo ya conocimiento del uso de los registros en ensamblador. Se realizara una práctica similar a las prácticas anteriores por lo que sera algo sencillo de comprender y desarrollar.

## Objetivo
Conocer el uso de la palabra div y aprender a realizar divisiones en ensamblador. 

## Introducción
En esta práctica se tratara de obtener el resultado de una división dos números enteros. Haciendo uso de la palabra div para realizar dicha operación.

## Metodologia
![image](https://user-images.githubusercontent.com/80478340/221344136-6399a791-58d8-4c0d-b45b-377a8d25850b.png)

Se utiliza para realizar operaciones de división en una computadora.

* **section.bss **
Se utiliza para reservar espacio en memoria para la variable 'resultado'.

* **section.text **
Se encuentra el código principal después de esta linea y se indican las instrucciones que se van a realizar paso por paso.

* **global_start**
Empieza a correr el programa.

* **mov bx** 
Se almacena el valor de 2 en bx.

* **mov dx** 
Se encarga de borrar el registro

* **mov ax**
Se almacena el valor de 8 en ax.

* **div bx**
Se realiza la división de AX entre BX utilizando la instrucción div .

* **mov [resultado]**
Se encarga de remplazar el valor de la variable señalada.

* **add ax 48**
Convierte el resultado de la multiplicación a representación en ASCII..

* **mov ecx**
Imprime el numero de bytes

* **int 0x80**
Se utiliza para indicar que se va a imprimir el mensaje de consola.

* **mov eax, 1** 
Se utiliza para comprobar si existen errores o no.

* **int 0x80**
Se utiliza para terminar el programa.

## Resultados
Se obtiene la impresión del resultado de la división entre los números 8 y 2, dando como resultado:
![image](https://user-images.githubusercontent.com/80478340/221344563-849546b4-c179-44cd-85ce-c28058c166d4.png)

## Análisis 
Los resultados de esta practica fueron los esperados, ya que concluyó de buena manera y se presento el resultado esperado en primera instancia.

## Conclusiones
Es un programa muy sencillo y fácil de realizar, aunque un poco complicado a la vez ya que su complejidad radica en tener que convertir el resultado a su representación en ASCII.

# Práctica No. 7 - Desplazamiento a la izquierda

## Resumen

La práctica consiste en mover un bit a la izquierda una cantidad determinada de veces, según el operando fuente y mostrar los resultados en la consola para entender su funcionamiento. 

## Objetivo

El objetivo es comprender la instrucción de desplazamiento ya sea a la derecha o izquierda y su aplicación en el conocimiento previo y actual.

## Introducción

La práctica se basa en instrucciones previamente vistas para mover un bit hacia un lado n cantidad de veces y reflejar el resultado cambiado. 
La instrucción "shl" (shift left), realiza una operación aritmética que desplaza los bits hacia la izquierda y rellena los espacios vacíos con ceros.

## Metodología
![image](https://user-images.githubusercontent.com/80478340/222879367-762eaf5d-44c2-494d-97e4-733422c023fd.png)

* En esta oportunidad, se continúa utilizando instrucciones básicas que ya se han visto en prácticas anteriores, por lo tanto, no se explicarán con detalles.
* Se traslada el número 2 al registro ebx.
* Se ejecuta la instrucción SHL para desplazar un byte hacia la izquierda. Esto implica multiplicar el valor de ebx por 2^2 (4), por lo que ahora ebx almacena el valor 8.
* Se agrega el valor 48 para convertir el valor de ebx a su equivalente en ASCII.
* Se utilizan las instrucciones estándar para imprimir el resultado en la consola.
* Por último, se finaliza la ejecución del programa.
* Shl se utiliza para realizar el desplazamiento a la izquierda del byte.

## Resultados
![image](https://user-images.githubusercontent.com/80478340/222879193-7143ad27-1969-4ce4-8b60-2f570975f123.png)

Se obtiene el resultado esperado y se muestra en la consola un número 8, el cual es el resultado del desplazamiento hacia la izquierda en un byte del valor 2 almacenado en el registro ebx.

## Análisis

Se logró obtener el resultado esperado sin dificultades significativas, ya que la instrucción de desplazamiento a la izquierda es relativamente fácil de comprender y aplicar. Como resultado, se alcanzó el objetivo de la práctica, lo que nos permite tener una mejor comprensión del desplazamiento de bytes hacia la izquierda.

## Conclusiones

Estas prácticas son útiles para verificar que se han dominado los conocimientos básicos, lo que facilita la comprensión de nuevas instrucciones. En este caso, la instrucción de desplazamiento a la izquierda resultó ser fácil de comprender y aplicar sin mayores dificultades.

# Práctica No. 8 - Desplazamiento a la derecha

## Resumen

En esta práctica, se llevará a cabo el desplazamiento hacia la derecha de un bit en una cantidad determinada de veces, según lo indique el operando fuente. Además, se mostrarán en la consola los resultados obtenidos, con el objetivo de comprender el funcionamiento de la instrucción de desplazamiento y aplicar los conocimientos previos para su mejor entendimiento.

## Introducción

En esta práctica se emplearán instrucciones ya conocidas en prácticas anteriores. Se llevará a cabo el desplazamiento hacia un lateral de un bit en una cantidad determinada, con el fin de mostrar los cambios que se producirán en el resultado final.

La instrucción "shr" (shift right) es una operación aritmética que desplaza los bits de un operando hacia la derecha y completa los bits vacíos con ceros o unos, dependiendo del valor del bit más significativo antes del desplazamiento.

## Metodología

![image](https://user-images.githubusercontent.com/80478340/222879302-6157dc0e-bf60-4d35-aa91-4d05b93c933b.png)

* En este caso, se están utilizando instrucciones básicas previamente aprendidas en prácticas anteriores, pero con la adición de un par de líneas más para imprimir el salto de línea y el retorno de carro. 
* Para ello, se declara una variable llamada "ln" en la sección .data que contiene los valores de salto de línea (10) y retorno de carro (13). 
* También se define una constante que especifica la longitud de estos caracteres. 
* Luego, se asigna el valor 8 al registro ebx y se realiza un desplazamiento hacia la derecha en un byte utilizando la instrucción SHL, lo que divide el valor de ebx por 2 y lo deja con el valor de 4.
* A continuación, se agrega 48 al resultado de ebx para convertirlo a su equivalente en ASCII. 
* Finalmente, se imprimen las instrucciones típicas para mostrar el resultado en la consola, incluyendo el salto de línea y el retorno de carro definidos previamente. 
* La variable "ln" se imprime en la pantalla utilizando la longitud especificada por "lonln". Por último, el programa finaliza.

## Resultados
![image](https://user-images.githubusercontent.com/80478340/222879320-385128c6-32e8-486c-a24d-779a3a8faebd.png)

En esta práctica, se llevo a cabo el desplazamiento hacia la derecha de un bit en una cantidad determinada de veces, según lo indique el operando fuente. Además, se mostrarán en la consola los resultados obtenidos, con el objetivo de comprender el funcionamiento de la instrucción de desplazamiento y aplicar los conocimientos previos para su mejor entendimiento.

## Análisis

Al igual que en la práctica anterior, el resultado fue el esperado y sin obtener complicaciones, se logro completar la práctica en poco tiempo.

## Conclusiones

Al completar la práctica anterior, esta desde luego no fue para nada complicada ya que en esencia es la misma práctica, solo que esta vez recorriendo hacia la derecha el byte, en lugar de hacia la izquierda. Aplicando correctamente ambos desplazamientos sin demasiada complejidad y completando el objetivo de dicha práctica.

# Práctica No. 9 - Rotación a la izquierda

## Resumen
En esta práctica se enseña el uso de la instrucción de rotación, la cual puede ser aplicada tanto a la izquierda como a la derecha, similar a la instrucción de desplazamiento. Se mostrarán los efectos que produce al utilizarla con algunos registros que contienen algún número.

## Objetivo
El objetivo de esta práctica es comprender el funcionamiento de la instrucción de rotación. Se utilizarán conocimientos previos para reforzar y comprender dicha instrucción, así como para adquirir nuevos conocimientos.

## Introducción
En esta práctica se utilizarán varias instrucciones vistas en prácticas anteriores. Se rotará un byte hacia la izquierda, el cual tiene un valor inicial, utilizando la instrucción "rol". Se imprimirá el resultado final en la consola para observar el efecto de dicha rotación.

La instrucción "rol" (rotate left) es una operación aritmética que desplaza los bits de un operando hacia la izquierda y traslada el bit más significativo al bit menos significativo. Si se produce un acarreo (carry), el bit menos significativo se establece en 1, de lo contrario se establece en 0.

## Metodología 

![image](https://user-images.githubusercontent.com/80478340/222879001-c3b8d272-2438-4455-a3a8-e086df3433f1.png)

En la sección de datos del programa se definen: 

* Salto de línea con retorno de carro. 
* Se reserva un byte en la sección siguiente para almacenar el resultado de una rotación a la izquierda de un byte inicial de 128 utilizando la instrucción "rol bl, 1". 
* Se suma un 48 al resultado para convertirlo en su equivalente en ASCII. 
* Se imprimen los salto de línea con retorno de carro. 
* Finalmente, se llama al sistema para salir del programa. 

## Resultados

![image](https://user-images.githubusercontent.com/80478340/222878987-50995f1e-f092-4a33-94aa-69931f0c78d0.png)

Los resultados obtenidos de imprimir las diferentes cadenas de caracteres y el resultado de rotar un byte hacia la izquierda.

# Práctica No. 10 - Rotación a la derecha

## Resumen

En esta práctica se muestra el funcionamiento de la instrucción de rotación, dicha instrucción puede ser aplicada tanto a la izquierda como a la derecha al igual que la instrucción de desplazamiento. Mostrando los efectos que aplica al usarlo con algunos registros que contienen algún número.

## Objetivo

Comprender el funcionamiento de la instrucción de rotación. Aplicando conocimientos pasados para reforzar y comprender dichos conocimientos y, adquiriendo otros nuevos.

Introducción

Se ejecutarán varias instrucciones vistas en prácticas pasadas, donde en esta ocasión se tratará de rotar un byte hacia la derecha que tiene un valor inicial utilizando la instrucción "ror", dicho resultado final será impreso a través de consola para conocer el efecto que tuvo dicha rotación.

La instrucción "ror" (rotate right), es una operación aritmética que desplaza los bits de un operando hacia la derecha y traslada el bit menos significativo al bit más significativo. Si se produce un acarreo (carry), el bit más significativo se establece en 1, de lo contrario se establece en 0.

# Metodología 

![image](https://user-images.githubusercontent.com/80478340/222878643-5a4cb12d-b68a-4c61-996a-b7b5517cf34f.png)

* En esta práctica, se definen un salto de línea con un retorno de carro. 
* En la siguiente sección, se reserva un byte para almacenar el resultado de la rotación. Un byte con un valor inicial de 128 se rota a la derecha usando la instrucción "ror bl, 1".
* 48 se suma al resultado para obtener su equivalente ASCII. 
* El salto de línea con el retorno de carro. 
* Finalmente, se realiza una llamada al sistema para salir del programa. 

# Resultados 

![image](https://user-images.githubusercontent.com/80478340/222878684-0beffa16-4a65-4029-8187-ba3e6ba41d23.png)

Similar a la práctica anterior, se obtuvo el resultado esperado de manera sencilla y se cumplió el reto propuesto, para mostrar información útil al imprimir el resultado final. Se comprendió mejor el funcionamiento de la instrucción de rotación y se adquirieron más habilidades en lenguaje ensamblado para resolver pequeños problemas.

# Análisis 

El resultado obtenido cumplió con las expectativas y  mostrar información útil en la consola. La instrucción de rotación se aplicó sin complicaciones y se observan sus efectos en el resultado final.

# Conclusiones 

Con estas prácticas se mejoraron el conocimiento y las habilidades en lenguaje ensamblado, comprendiendo mejor el funcionamiento de la instrucción de rotación y cómo puede aplicarse en diferentes situaciones. Es importante seguir practicando y resolviendo pequeños problemas para mejorar la comprensión del lenguaje y desarrollar habilidades en su uso.

# Práctica No. 11 - Entrada de datos en consola

## Resumen

En este código, se le permite al usuario ingresar un número y se mostrara en la pantalla un mensaje que indica dicho número. Con este fin, se establecen variables para guardar los mensajes y el número en la sección de datos. A continuación, se emplean llamadas al sistema para imprimir los mensajes y leer el número que ha ingresado el usuario.

## Objetivo

Desarrollar un programa que sea más completo y que permita realizar operaciones matemáticas básicas utilizando los números que el usuario ha ingresado.

## Introducción

El siguiente código en lenguaje ensamblador tiene como función presentar una forma sencilla para que el usuario ingrese un número y se muestre en la pantalla junto con un mensaje previamente establecido. El programa se ejecutará en la consola y hará uso de llamadas al sistema para manejar la entrada y salida de datos.

## Metodología

![image](https://user-images.githubusercontent.com/80478340/224458620-8435483f-5f3d-458e-ae3e-589013943b97.png)

![image](https://user-images.githubusercontent.com/80478340/224458692-8e909467-1e33-4b71-915b-aef04a256f32.png)

![image](https://user-images.githubusercontent.com/80478340/224458717-f8de4d97-fbf4-45ad-945c-12260c245d4c.png)

### Sección de datos

**Msg1:** Contiene el mensaje "Introducir un numero" y un carácter de nueva línea (representado por 10 en código ASCII).
**Msg1Len:** Esta constante almacena la longitud de la cadena Msg1.
**Msg2:** Contiene el mensaje "El numero que ingresaste es: ".
**Msg2Len:** Esta constante almacena la longitud de la cadena Msg2.
**Msg3:** Es un carácter de nueva línea (representado por 10 en código ASCII).
**numero:** Es una variable que se utiliza para almacenar el número ingresado por el usuario.

### Sección de texto

**_start.** ES EL punto de entrada del programa.
**mov eax, 4** carga el valor 4 en el registro eax, que indica que se va a realizar una llamada al sistema para imprimir un mensaje en la salida estándar.
**mov ebx, 1** carga el valor 1 en el registro ebx, que indica que se va a imprimir en la salida estándar (stdout).
**mov ecx, Msg1 **carga la dirección de memoria de la cadena Msg1 en el registro ecx, que es el argumento que se pasa a la llamada al sistema.
**mov edx, Msg1Len** carga el valor de la constante Msg1Len en el registro edx, que indica la longitud del mensaje a imprimir.
**int 0x80** realiza la llamada al sistema para imprimir el mensaje en la salida estándar.
**Msg2 y Msg3 y el número** realizan lo mismo que las anteriores, pero para imprimir los mensajes ingresado por el usuario.
** mov eax, 1; mov ebx, 0; int 0x80** realizan una llamada al sistema para salir del programa, devolviendo el valor 0 al sistema operativo.

## Resultados

![image](https://user-images.githubusercontent.com/80478340/224458793-af584481-c012-44c6-93ec-4743edb9e522.png)

## Análisis

En términos generales, este código es una buena manera de empezar a entender cómo se realizan operaciones de entrada y salida en lenguaje ensamblador. Los resultados obtenidos fueron satisfactorios, ya que se logró imprimir el mensaje en la consola según el número ingresado por el usuario. Sin embargo, para comprender programas más complejos es necesario prestar más atención y seguir aprendiendo sobre el tema.

## Conclusiones

El código nos proporciona una guía sobre cómo leer un número ingresado por el usuario en la consola. Para ello, se establecen variables en la sección de datos para almacenar los mensajes y el número, y se usan llamadas al sistema para imprimirlos y leer el número ingresado.

Esta implementación puede ser una buena base para construir programas más avanzados que involucren la entrada y salida de datos. Aunque es importante destacar que puede ser necesario dedicar tiempo adicional para comprender y mejorar las habilidades en su uso.

# Práctica No. 12 - Salto incondicional

## Resumen:
El siguiente programa en lenguaje ensamblador tiene dos cadenas de caracteres y dos etiquetas. Una de las etiquetas tiene una instrucción de salto incondicional. El programa imprime la segunda cadena y luego sale usando llamadas al sistema por medio de la interrupción 0x80. Este programa sirve para introducirnos al tema de los saltos condicionales e incondicionales.

## Objetivo:
El objetivo de esta practica es aprender y demostrar cómo funcionan los saltos condicionales e incondicionales.

## Introducción:
En lenguaje ensamblador, la instrucción "jmp" es usada para transferir el control del programa a otra sección de código. Esta instrucción puede ser incondicional o condicional, lo que significa que el salto sólo se hace si se cumple cierta condición. Saber cómo usar correctamente la instrucción "jmp" es crucial en la programación en lenguaje ensamblador porque permite crear estructuras de control de flujo del programa y mejorar la eficiencia del código.

## Metodología
![image](https://user-images.githubusercontent.com/80478340/226087170-9916ae6a-501f-4a23-b270-f0d1199d518f.png)
![image](https://user-images.githubusercontent.com/80478340/226087188-c5379609-91ea-4ff1-925d-b1f0145ab10f.png)

* El programa comienza con una sección de datos donde se definen dos cadenas de texto, "Etiqueta 1" y "Etiqueta 2", cada una seguida de caracteres de salto de línea y retorno de carro. Las longitudes de ambas cadenas se definen como constantes usando la directiva "equ".
* La sección "bss", que es un área de memoria reservada para datos no inicializados. En este programa, se reserva memoria adicional aunque no se usa.
* La sección "text" contiene el código principal del programa, con la función "_start" como inicio. La primera instrucción es un salto incondicional a la etiqueta2.
* La función etiqueta1 imprime la cadena "Etiqueta 1", mientras que la función etiqueta2 imprime la cadena "Etiqueta 2". Ambas funciones utilizan la misma secuencia de instrucciones para imprimir en la pantalla: cargan los registros adecuados y llaman a la función de sistema "write" usando "int 0x80".
* Después de imprimir ambas cadenas, el programa llama a la función "exit" para finalizar la ejecución.

## Resultados

![image](https://user-images.githubusercontent.com/80478340/226087245-e21af471-a9b6-40a9-a2d8-c347e0c38ecd.png)

## Análisis
La práctica se llevó a cabo con éxito, demostrando el funcionamiento de los saltos incondicionales de una manera sencilla pero efectiva.

## Conclusión 

Este código muestra cómo utilizar la instrucción "jmp" y las etiquetas en lenguaje ensamblador para realizar tareas específicas en un programa, como saltar a una sección de código en particular. Este ejemplo proporciona una buena introducción al uso de estas instrucciones y etiquetas, lo que puede ser útil para tareas más complejas en futuros proyectos de programación en ensamblador.

# Práctica No. 13 - Salto condicional

## Resumen
En esta práctica se presenta un programa en lenguaje ensamblador que realiza una operación de división entre dos números y muestra el resultado en la pantalla. La particularidad de este programa es que utiliza saltos condicionales para verificar si el segundo número es cero antes de realizar la división y mostrar un mensaje de error en caso de ser así.

## Objetivo
El objetivo de esta práctica es aprender y demostrar el uso de saltos condicionales en ensamblador, los cuales permiten tomar decisiones basadas en comparaciones entre valores.

## Introducción
Los saltos condicionales son instrucciones que se utilizan en el control de flujo de un programa para desviar el proceso a una dirección de memoria específica si se cumple una determinada condición. En esta práctica, se utiliza la instrucción "Jump if Equal" para comprobar si el segundo número es cero antes de realizar la división, evitando así errores en el programa.

## Metodología
![image](https://user-images.githubusercontent.com/80478340/226087509-855fbf74-3496-415d-8ffd-1d60af4009e5.png)
![image](https://user-images.githubusercontent.com/80478340/226087299-8aa683e1-34c2-4ed4-9b15-de5282f0112d.png)

* El programa comienza definiendo una cadena de caracteres llamada "msg" en la sección .data, que contiene un mensaje de error que se mostrará si el segundo número en la división es igual a cero. La longitud de la cadena "msg" se almacena en la variable "lonmsg". 
* En la sección .bss se reserva un byte de memoria para almacenar el resultado de la división.
* En la sección .text del programa, la etiqueta "_start" indica el inicio del programa. Se mueven los valores necesarios a los registros para realizar la división. Específicamente, se mueve el valor 0  al registro ebx, que es el divisor. 
* Se realiza una comparación para determinar si el divisor es cero. Si esto ocurre, el programa salta a la etiqueta "escero" para mostrar el mensaje de error.
* Si el divisor no es cero, se ejecuta la instrucción "div ebx" para realizar la división del valor almacenado en el registro eax por el valor en ebx. 
* Se convierte el resultado de la división en un carácter ASCII correspondiente al dígito numérico obtenido, sumando 48 al registro ebx. 
* El resultado se almacena en la memoria reservada en la sección .bss.
* Después, se usa la interrupción 0x80 para mostrar el resultado en la pantalla. En particular, se mueve el valor 4 al registro eax para indicar que se utilizará la función de salida estándar (stdout). 
* Se mueve el valor 1 al registro ebx para indicar que se escribirá en la salida estándar, y se mueve la dirección de memoria de la variable "resultado" al registro ecx para obtener el valor del resultado. 
* Se mueve el valor 1 al registro edx para indicar que se escribirá un byte en la salida estándar.
* Si el divisor es cero, el programa salta a la etiqueta "escero", donde se utilizan instrucciones similares para mostrar el mensaje de error.
* Una vez que se ha mostrado el resultado o el mensaje de error, el programa salta a la etiqueta "salir". Allí, se utilizan instrucciones para finalizar el programa. 
* Se mueve el valor 1 al registro eax para indicar que se utilizará la función de salida de programa. Se mueve el valor 0 al registro ebx para indicar que el programa ha finalizado correctamente.
* Finalmente, se utiliza la interrupción 0x80 para salir del programa.

## Resultados
![image](https://user-images.githubusercontent.com/80478340/226087571-7dc91364-0073-4027-aecc-5ae2c866dae4.png)

## Análisis
Se evaluó el comportamiento de los saltos condicionales y su impacto en situaciones específicas para modificar el flujo del programa y lograr su objetivo. En este caso, el código en ensamblador demuestra cómo utilizar diversas instrucciones y técnicas para crear un programa simple pero útil. Se utilizan saltos condicionales para evitar la división por cero y dirigir el flujo del programa en consecuencia.

## Conclusiones
Este ejemplo destaca cómo aplicar técnicas de programación en ensamblador para crear programas básicos y funcionales

# Práctica No. 14 - División con entrada de datos

## Resumen 
En esta práctica se presenta un pequeño programa en lenguaje ensamblador que tiene como objetivo solicitar al usuario un dividendo, realizar la división correspondiente y mostrar el resultado obtenido. Si el divisor es cero, el programa mostrará un mensaje de error. Para llevar a cabo esta tarea, el código utiliza varias llamadas al sistema que permiten la interacción con el usuario y la realización de las operaciones matemáticas requeridas.

## Objetivo
El propósito de este programa es demostrar cómo se pueden utilizar diferentes llamadas al sistema y técnicas en ensamblador para crear un programa funcional que realice una tarea específica. En este caso, se muestra cómo interactuar con el usuario y realizar operaciones matemáticas sencillas de manera efectiva y con manejo de errores.

## Introducción
El programa se enfoca en la interacción con el usuario para solicitar datos de entrada, realizar la operación matemática y mostrar el resultado correspondiente. Además, se debe controlar la situación en la que el divisor sea cero, lo que requiere el uso de saltos condicionales y manejo de excepciones. En resumen, este programa es una muestra de cómo utilizar diferentes técnicas de programación en ensamblador para lograr un objetivo específico.

## Metodología
![image](https://user-images.githubusercontent.com/80478340/226087975-dd1f95ac-8a04-4857-96fc-ad3f6816bb91.png)
![image](https://user-images.githubusercontent.com/80478340/226087986-3c4fd354-9716-4235-adec-30ecfbfdca93.png)
![image](https://user-images.githubusercontent.com/80478340/226087995-bd46626f-d391-4f0b-95dd-7e1f99017ba2.png)

* El archivo de sección ".data" contiene dos cadenas de caracteres, "msg1" y "msg2". La primera cadena, "msg1", se utiliza para solicitar al usuario que ingrese un número a ser dividido. La etiqueta "lnmsg1" se utiliza para calcular la longitud de la cadena "msg1". 
* La segunda cadena, "msg2", se utiliza para informar al usuario si el divisor es cero y no se puede realizar la división. La etiqueta "lnmsg2" se utiliza para calcular la longitud de "msg2".
* La sección ".bss" contiene dos variables, "num" y "resultado", ambas con una longitud de un byte para almacenar el número ingresado por el usuario y el resultado de la división.
* La sección ".text" es donde se encuentra el código real. El programa comienza en la etiqueta "_start". El primer paso es mostrar el mensaje "Ingrese el dividendo:" al usuario usando la llamada al sistema "write". 
* El descriptor de archivo "1" se utiliza para enviar la salida al terminal del usuario, la cadena de caracteres se encuentra en "msg1", y su longitud se encuentra en "lnmsg1".
* El programa solicita al usuario que ingrese un número utilizando la llamada al sistema "read". 
* El descriptor de archivo "1" se utiliza para leer la entrada del usuario desde el teclado. El número ingresado por el usuario se almacena en la ubicación de memoria "num" y se lee solo un byte ya que se espera que el usuario ingrese un solo dígito.
* A continuación, se convierte el valor ingresado en "num" de ASCII a su valor numérico real mediante la resta de 48 del valor ASCII del dígito '0'. 
* El programa verifica si el divisor es cero. Si el divisor es cero, se muestra un mensaje de error utilizando la llamada al sistema "write" con la cadena de caracteres "msg2" y su longitud "lnmsg2". Si el divisor no es cero, se realiza la división utilizando la instrucción "div".
* El resultado se almacena en el registro "eax", que luego se convierte de vuelta a ASCII agregando 48 al valor. El resultado convertido se almacena en la ubicación de memoria "resultado". 
* Se muestra el resultado al usuario usando la llamada al sistema "write", la ubicación de memoria "resultado", y su longitud.
* El programa luego salta a la etiqueta "salir" y finaliza con la llamada al sistema "exit". En resumen, el programa solicita al usuario un dividendo, realiza la división y muestra el resultado en pantalla, manejando la situación en la que el divisor es cero.

## Resultados
![image](https://user-images.githubusercontent.com/80478340/226087895-55ffa44d-9de6-4465-8af2-c7030f4d66c6.png)


## Análisis
Esta práctica permite aplicar conocimientos previos de programación en ensamblador para crear un programa que realiza tareas específicas utilizando llamadas al sistema y operaciones aritméticas simples. Aunque puede parecer sencilla, la práctica requiere un conocimiento detallado de cómo funciona el sistema operativo y cómo interactúa con el hardware.

## Conclusiones
El programa es un ejemplo práctico de cómo se puede utilizar el lenguaje ensamblador para interactuar directamente con la CPU y el sistema operativo. Es una herramienta útil para comprender la interacción entre el hardware y el software y para aprender cómo se pueden realizar tareas precisas y específicas utilizando el ensamblador.