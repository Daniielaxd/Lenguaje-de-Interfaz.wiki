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

**2.10 Manipulación de la pila**

En ensamblador, la pila es un conjunto de espacios de memoria reservados para proporcionar un espacio de almacenamiento temporal mientras el programa se está ejecutando.

La pila se rige por el principio LIFO (Last In First Out), lo que significa que el último dato que se introduce en la pila es el primero que se saca.

En ensamblador, hay dos instrucciones específicas para manipular la pila: PUSH y POP.

* La instrucción **PUSH** permite almacenar el contenido del operando en la parte superior de la pila.

* La instrucción **POP** toma el último dato almacenado en la pila y lo carga al operando.

![](https://i.ytimg.com/vi/j1HpGAOOfbo/mqdefault.jpg)

