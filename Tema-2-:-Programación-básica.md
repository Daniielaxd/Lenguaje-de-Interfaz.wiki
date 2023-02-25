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

