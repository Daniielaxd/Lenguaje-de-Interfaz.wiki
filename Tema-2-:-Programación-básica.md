# 2.1 Ensamblador (y ligador) a utilizar

NASM (Netwide Assembler) es un ensamblador libre y multiplataforma para la arquitectura x86, capaz de generar código ensamblado para diversas plataformas tanto antiguas como modernas.

Su estructura de lenguaje está destinada a ser simple y directa. Es compatible con Pentium, P6, MMX, 3DNow! además, códigos de operación SSE, y tiene capacidad a gran escala. Incorpora también un desensamblador.

NASM utiliza la sintaxis de Intel para el lenguaje ensamblado x86. Además, evita características como la generación automática de sobreescritura (override) de segmentos y la directiva relacionada ASSUME utilizada por el MASM y los ensambladores relacionados con él.

<img src="https://4.bp.blogspot.com/-TwNTDOPH-lg/XHY8VQE8CfI/AAAAAAAADOw/0YlG6JnOXYskWqulQHgI0GOi3fVnkAZUgCLcBGAs/s1600/1200px-Netwide_Assembler.png" width="500">


# 2.2 Ciclos numéricos

Existen ocasiones en las que es necesario hacer que el programa no siga una secuencia lineal, sino que repita varias veces una misma instrucción o bloque de instrucciones antes de continuar con el resto del programa, es por esto que se utilizan los ciclos.

Existen 5 tipos de ciclos predefinidos en ensamblador, algunos de los ciclos predefinidos de ensamblador son los siguientes:

* LOOP:
Este ciclo decrementa el valor del registro contador CX, si el valor contenido en CX es cero, ejecuta la siguiente instrucción. En caso contrario, se perderá el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

* LOOPE:
Esta función decrementa el valor del registro CX, si el valor contador contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario aumentaría el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

* LOOPNE:
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario aumentaría el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loope.

* LOOPZ:
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario aumentaría el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo:

* LOOPNZ:
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario aumentaría el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loopz.


# 2.3 Captura basica de cadenas

Dentro del lenguaje ensamblador no existe el tipo de dato cadena (string en otros lenguajes), por lo que para utilizarla es necesario tratar a las cadenas como un conjunto de caracteres reservados bajo el nombre de una sola variable.

El lenguaje ensamblador cuenta con instrucciones que por su naturaleza sirven para el manejo de cadenas, estas son:

* MOVSB:
Mueve un byte desde una localidad de memoria hasta otra.

* MOVSW:
Mueve una palabra desde una localidad de memoria hasta otra.

* LODSB:
Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.

* LODSW:
Carga en el registro acumulador (AX) el valor de la localidad de memoria determinada por DS:SI.

# 2.4 Comparación y prueba

Son instrucciones especiales con las que cuenta el microprocesador, estas son CMP y TEST respectivamente.

* Comparación (CMP):
Esta instrucción compara los dos valores que se le den como parámetros y modifica las banderas de signo (SF), de cero (ZF) y de acarreo (CF) según sea necesario.

* Prueba (TEST):
Verifica que los valores que se le introduzcan como parámetros sean iguales relizando la operación lógica AND, no almacena ningún resultado pero modifica banderas según sea necesario.

# 2.5 Saltos

Son instrucciones que permiten al programador cambiar el orden de ejecución del programa según sea necesario, dentro de ensamblador existen dos tipos de salto principales: condicionales e incondicionales.

## Saltos Incondicionales:

Los saltos incondicionales se utilizan mediante la instrucción JMP, la cual transfiere el control a la línea especificada después de la palabra JMP, la cual puede ser un valor directo o una etiqueta.

También se puede contar como un salto incondicional la instrucción CALL, la cual llama una procedimiento y al terminarla devuelve el control a la línea siguiente de donde se inicio la llamada a procedimiento, pero eso se ve con más detalle en la sección 3.1.

## Saltos Condicionales:

Los saltos condicionales transfieren el control del programa a la ubicación que se les dé como parámetro si al hacer una comparación se cumple la condición establecida en el salto, los saltos condicionales son los siguientes:

* **JA (Jump if Above):**
Salta cuando el valor es superior, su condición es equivalente al salto JNBE (Jump if Not Below or Equal).

* **JAE (Jump if Above or Equal):**
Salta cuando el valor es superior o igual, su condición es equivalente al salto JNB (Jump if Not Below).

* **JB (Jump if Below):**
Salta cuando el valor es menor, su condición es equivalente al salto JNAE (Jump if Not Above or Equal).

* **JBE (Jump if Below or Equal):**
Salta cuando el valor es menor o igual, su condición es equivalente al salto JNA (Jump if Not Above).

* **JE (Jump if Equal):**
Salta cuando el valor es igual.

* **JZ (Jump if Zero):**
Salta cuando el valor es cero.

* **JNE (Jump if Not Equal):**
Salta cuando el valor no es igual.

* **JNZ (Jump if Not Zero):**
Salta cuando el valor no es cero.

* **JG (Jump if Greater):**
Salta cuando el valor es mayor, su condición es equivalente al salto JNLE (Jump if Not Less or Equal).

* **JGE (Jump if Greater or Equal):**
Salta cuando el valor es mayor o igual, su condición es equivalente al salto JNL (Jump if Not Less).

* **JL (Jump if Less):**
Salta cuando el valor es menor, su condición es equivalente al salto JNGE (Jump if Not Greater or Equal).

* **JLE (Jump if Less or Equal):**
Salta cuando el valor es menor o igual, su condición es equivalente al salto JNG (Jump if Not Greater).

# 2.6 Ciclos condicionales

En el ámbito de la programación, en algunas ocasiones es necesario repetir una instrucción varias veces, sin embargo, el número de veces que se necesita repetir no siempre es fijo o conocido de antemano. Para abordar este problema, existen los bucles condicionales, que continúan ejecutando la instrucción mientras se cumpla una condición específica y se detienen cuando se cumple.

En el lenguaje de programación de ensamblador, no hay una construcción predefinida para los bucles condicionales. En su lugar, los programadores pueden crear ciclos usando saltos incondicionales que se repiten hasta que se cumple una condición especificada por el programador.

![](https://static.wixstatic.com/media/1de218_2458d176b3fc45e384916ab5336328df~mv2.jpg/v1/fill/w_740,h_381,al_c,lg_1,q_80,enc_auto/1de218_2458d176b3fc45e384916ab5336328df~mv2.jpg)

# 2.7 Incremento y decremento

El incremento y decremento son operaciones comunes en la programación en lenguaje ensamblador. Estas operaciones se utilizan para modificar el valor de un registro o memoria en una unidad, ya sea para contar o para acceder a elementos de un arreglo.

En el caso del incremento, el valor del registro o memoria aumenta en una unidad, mientras que en el decremento, el valor disminuye en una unidad. Estas operaciones se pueden realizar de manera explícita mediante la adición o sustracción de 1 al valor actual del registro o memoria.

Además, en el lenguaje ensamblador, se pueden usar instrucciones específicas como INC y DEC para realizar el incremento y decremento de forma más eficiente. Es importante tener en cuenta que estas operaciones pueden afectar el estado de los flags del procesador, lo que puede influir en el flujo de ejecución del programa.

**INC**
Incrementa en uno el valor contenido dentro del registro que se le dé como parámetro.

**DEC**
Reduce en uno el valor contenido dentro del registro que se le dé como parámetro.

# 2.8 Captura de cadenas con formato

La captura de cadenas con formato es útil para manipular, comparar o buscar datos dentro de bloques de información. Para lograr esto, se utilizan instrucciones específicas en lenguaje ensamblador, tales como:

* MOVC: que mueve un carácter de una cadena a otra ubicación.
* MOVW: que mueve una palabra (dos bytes) de una cadena a otra ubicación.
* CMPC: que compara un carácter de una cadena con otro carácter.
* CMPW: que compara una palabra de una cadena con otra palabra.
* SCAC: que busca un carácter específico dentro de una cadena.
* SCAW: que busca una palabra específica dentro de una cadena.
* LODC: que carga un carácter de una cadena en un registro.
* LODW: que carga una palabra de una cadena en un registro.
* STOC: que guarda un carácter en una ubicación específica de una cadena.
* STOW: que guarda una palabra en una ubicación específica de una cadena.

Estas instrucciones permiten una manipulación más eficiente de las cadenas de texto dentro de los programas escritos en lenguaje ensamblador.

![](https://1.bp.blogspot.com/-gz6otCOXByk/XnFTOL9I5EI/AAAAAAAAPoQ/7kGpRNCQbH0L58oFr6IWXxrq2dSM1U9oQCNcBGAsYHQ/s640/captura.png)

# 2.9 Instrucciones aritméticas

El lenguaje ensamblador cuenta con cuatro operaciones aritméticas básicas, cada una con su propia función específica:

La instrucción **ADD** se utiliza para sumar los valores de los operandos y almacenar el resultado en el primer operando.

Por ejemplo:

> ADD al, bl: Suma los valores de los registros al y bl, y guarda el resultado en al.

La instrucción **SUB** se utiliza para restar el segundo operando del primer operando y almacenar el resultado en el primer operando.

Por ejemplo:

> SUB al, bl: Resta el valor de bl al valor de al y almacena el resultado en al.

La instrucción **MUL** se utiliza para multiplicar el contenido del acumulador por el operando, y el resultado se almacena en el registro AX. Esta instrucción solo requiere que se indique el valor por el que se multiplicará, ya que el resultado siempre se guarda en el registro AX.

Por ejemplo:sería:

> MUL DX: Multiplica el valor almacenado en el registro acumulador (AX) por el valor en el registro DX.

La instrucción **DIV** se utiliza para dividir un número contenido en el acumulador entre el operando fuente, y luego guarda el cociente en el registro AL o AX, y el resto en el registro AH o DX, dependiendo si el operando es un byte o una palabra, respectivamente. Antes de ejecutar la instrucción DIV, es necesario que los registros DX o AH se encuentren en cero, por lo que es necesario usar la instrucción AAM para ajustar los valores antes de realizar la división.

Por ejemplo:

> AAM: Ajuste ASCII para la división.
> DIV bl: Esta instrucción divide los valores almacenados en los registros AX y BL.

# 2.10 Manipulación de la pila

En ensamblador, la pila es un conjunto de espacios de memoria reservados para proporcionar un espacio de almacenamiento temporal mientras el programa se está ejecutando.

La pila se rige por el principio LIFO (Last In First Out), lo que significa que el último dato que se introduce en la pila es el primero que se saca.

En ensamblador, hay dos instrucciones específicas para manipular la pila: PUSH y POP.

* La instrucción **PUSH** permite almacenar el contenido del operando en la parte superior de la pila.

* La instrucción **POP** toma el último dato almacenado en la pila y lo carga al operando.

![](https://i.ytimg.com/vi/j1HpGAOOfbo/mqdefault.jpg)

## 2.11 Obtención de cadena con representación decimal

En este modo, los datos son proporcionados directamente como parte de la instrucción.

Ejemplo:

![image](https://user-images.githubusercontent.com/80478340/224370456-5f6d7b83-ee74-418f-9a5a-21ec2663f34b.png)

## 2.12 Instrucciones lógicas

Las instrucciones lógicas son utilizadas para realizar operaciones lógicas con bits, lo que permite comparar y manipular valores binarios. Algunas de las instrucciones lógicas más comunes en el lenguaje ensamblador son AND, OR, XOR y NOT, que realizan operaciones lógicas booleanas con dos operandos. Por ejemplo:

**AND**
La instrucción AND (también conocida como "producto lógico") es una operación binaria que requiere de dos operandos y devuelve un resultado en el que solo se establecen los bits que son 1 en ambos operandos. En otras palabras, el resultado será 1 solo cuando los bits comparados en ambos operandos sean 1, mientras que el resultado será 0 en cualquier otro caso. En resumen, la instrucción AND se utiliza para realizar una operación de "producto lógico" entre dos operandos.

Ejemplo:

Se aplica el producto lógico a los valores de ax y bx.

> AND ax,bx

**OR**
La instrucción OR (también conocida como "suma lógica") es una operación binaria que requiere de dos operandos y devuelve un resultado en el que se establecen los bits que son 1 en al menos uno de los operandos. En otras palabras, el resultado será 1 si alguno de los bits comparados en ambos operandos es 1, mientras que el resultado será 0 solo si ambos bits son 0. En resumen, la instrucción OR se utiliza para realizar una "suma lógica" entre dos operandos.

Ejemplo:

Se aplica la suma lógica a los valores de ax y bx.

> OR ax,bx

**XOR**
La instrucción XOR (también conocida como "OR exclusivo") es una operación binaria que compara dos operandos y devuelve un resultado en el que solo se establecen los bits donde uno de los operandos es 1 y el otro es 0. En otras palabras, el resultado será 1 cuando uno de los bits sea 1 y el otro sea 0, mientras que el resultado será 0 cuando ambos bits sean iguales (ambos 1 o ambos 0). En resumen, la instrucción XOR se utiliza para realizar una suma lógica exclusiva entre dos operandos.

Ejemplo:

Se aplica la instrucción XOR a los valores de ax y bx.

> XOR ax,bx

**NOT**
La instrucción NOT es una operación la cual invierte los valores de los bits de un solo operando. Esta operación se realiza cambiando todos los bits 0 por 1 y los bits 1 por 0. 

Ejemplo:

Se aplica la negación al valor del registro ax.

> NOT ax

## 2.13 Desplazamiento y rotación

Las instrucciones de desplazamiento y rotación en programación son utilizadas para mover los bits de un operando hacia la izquierda o la derecha. Hay cuatro instrucciones de desplazamiento: shl, shr, sar y sal. Estas instrucciones tienen la misma estructura de operandos y significado.

### SHL (Shift Left = desplazamiento a la izquierda)

La instrucción shl (Shift Left = desplazamiento a la izquierda) desplaza los bits del operando hacia la izquierda, el número de posiciones determinado por el operando fuente. En cada desplazamiento, el bit de mayor peso del operando se mueve al bit CF del registro de estado, y el resto de los bits se desplazan una posición hacia la izquierda. La posición de menor peso se rellena con un 0.

### SAL (Shift Arithmetic Left = desplazamiento aritmético a la izquierda)

La instrucción sal (Shift Arithmetic Left = desplazamiento aritmético a la izquierda) se utiliza para multiplicar un operando interpretado con signo por una potencia de 2. Para lograr esto, se desplazan los bits del operando hacia la izquierda, introduciendo ceros por la derecha.

### SHR (Shift Right = desplazamiento a la derecha)

La instrucción shr (Shift Right = desplazamiento a la derecha) funciona de manera similar a shl, pero desplaza los bits hacia la derecha en lugar de hacia la izquierda.

### SAR (Shift Arithmetic Right = desplazamiento aritmético a la derecha)

La instrucción sar (Shift Arithmetic Right = desplazamiento aritmético a la derecha) también desplaza los bits del operando hacia la derecha, pero en cada desplazamiento, replica el bit de mayor peso (bit de signo) en lugar de introducir ceros por la izquierda.

## 2.14 Obtención de una cadena con la representación hexadecimal

El proceso para convertir un número binario a hexadecimal es fácil y se inicia dividiendo el número binario en grupos de cuatro bits, empezando desde la derecha hacia la izquierda. En caso de que el último grupo de bits sea menor a cuatro, se rellena con ceros para completar los cuatro bits necesarios. Por ejemplo, si tenemos el número binario 101011, lo dividimos en grupos de cuatro bits y nos queda:

> 10    ;1011

Rellenamos con ceros el último grupo (el de la izquierda):

> 0010    ;1011
después tomamos cada grupo como un número independiente y consideramos su valor en decimal:

> 0010 = 2    ;1011 = 11

No podemos representar este número hexadecimal como 211 porqué sería un error, por este motivo tenemos que sustituir todos los valores mayores a 9 por su respectiva representación en hexadecimal, con lo que obtenemos:

> 2BH    ;(Donde la H representa la base hexadecimal)

Para convertir de hexadecimal a binario, se toma cada dígito hexadecimal y se convierte a su equivalente binario, y se concatenan todos los grupos de 4 bits para obtener el número binario equivalente.

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/capture1.png?w=660)

## 2.15 Captura y almacenamiento de datos numéricos

En el lenguaje ensamblador, las variables numéricas son esenciales para realizar operaciones matemáticas con datos cuyos valores se desconocen en tiempo de compilación. La forma de utilizar estas variables es parecida a la de las variables de cadena, con la excepción de que en lugar de declararlas como "db", se las declara como "dw", lo que indica que se trata de variables numéricas.

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/primera.png?w=660)

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/capture2.png?w=660)

## 2.16 Operaciones básicas sobre archivos de disco

Un archivo se identifica por un nombre y contiene datos en formato binario. A diferencia de los lenguajes de alto nivel, en ensamblador el manejo de archivos es más complejo, pero aún es posible. Existen dos formas diferentes de utilizar archivos en ensamblador: la primera y más antigua es mediante bloques de control de archivo (FCB), mientras que la segunda es mediante handles o canales de comunicación. En los lenguajes de alto nivel, se pueden utilizar funciones especializadas para el manejo de archivos, como la creación, lectura o escritura de archivos.

### FCB (File Control Block)

Esta función posibilita la apertura de una cantidad significativa de archivos y la capacidad de generar volúmenes en dispositivos de almacenamiento. El control de archivos mediante FCB hace uso del servicio 0FH que se encuentra dentro de la instrucción 21h para llevar a cabo la apertura de un archivo.

Ejemplo:

> mov ah, 0FH                   →       Servicio para abrir un archivo.

> mov dx, OFFSET Archivo        →       Se carga la dirección del archivo a dx, ‘Archivo’ es una                                                                                     variable que contiene la dirección del archivo al que se desea acceder.

> Int 21h                       →       Se llama la interrupción 21h, la cual ejecutara el servicio 0FH.

### Handles

Este sistema proporciona una forma más sencilla para el manejo de errores, aprovecha la estructura de directorios del sistema operativo y es más fácil de utilizar para los programadores. El manejo de archivos por Handles se lleva a cabo mediante la utilización de tres servicios principales que facilitan la creación de archivos nuevos, la escritura de información en archivos ya existentes y el cierre de archivos abiertos.

> 3CH: Crea un nuevo archivo.

> 40H: Escribe sobre un archivo existente.

> 3EH: Cierra un archivo que se encuentre abierto.