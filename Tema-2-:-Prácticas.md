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

**section.bss **
Se utiliza para reservar espacio en memoria para la variable 'resultado'.

**section.text **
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

