# 3.1 Procedimientos

Un procedimiento es una serie de pasos que se siguen en conjunto para llevar a cabo una tarea específica. En el contexto de la programación, un procedimiento es un fragmento de código que contiene una serie de instrucciones que pueden ser accedidas desde cualquier parte del programa. Una vez que se ejecutan las instrucciones en el procedimiento, el programa continúa su ejecución normalmente, tomando el control de la siguiente línea después de la llamada al procedimiento.

Los procedimientos se utilizan para agrupar instrucciones que se necesitan ejecutar varias veces dentro de un programa. Esto significa que un procedimiento puede ser llamado varias veces durante la ejecución del programa principal, sin tener que reescribir el código. La cantidad de procedimientos que se usan en un programa puede variar dependiendo de su extensión y complejidad.

Para usar un procedimiento en un programa, es necesario definirlo y llamarlo. Al definir un procedimiento, se escriben las instrucciones que contiene. Al llamar al procedimiento, se transfiere el control al procedimiento para que sus instrucciones se ejecuten.

En ensamblador los procedimientos están conformados por las siguientes partes:

### Declaración del procedimiento:

Los procedimientos en ensamblador se declaran mediante la sintaxis nombre procedimiento Proc [far/near] dependiendo de si es un procedimiento cercano o lejano.

### Código del procedimiento:

Dentro del procedimiento se escribe el código de ensamblador que se quiere utilizar.

### Directiva de regreso:

Antes del final de un procedimiento en ensamblador se escribe la directiva de regreso ret,, la cual regresa el control a la línea desde donde fue llamado el procedimiento.

### Terminación del procedimiento:

Para terminar un procedimiento se escribe el nombre del procedimiento seguido de la palabra reservaba endp.

## Tipos de procedimientos

Existen dos tipos de procedimientos que se pueden utilizar en la programación en ensamblador:** internos y externos.**

**Procedimientos internos:** también conocidos como locales, se definen y se llaman dentro del mismo archivo de programa. Para utilizarlos, se escribe la palabra reservada "call" seguida del nombre del procedimiento.

**Procedimientos externos:** se crean de la misma manera que los internos, pero se encuentran en archivos separados al programa principal desde donde se hace la llamada al procedimiento. Para poder utilizarlos, se necesitan instrucciones adicionales.

> PUBLIC:
> Es necesario declarar como publico el procedimiento que se desea utilizar para que sea posible acceder a él desde otro programa.

> EXTRN:
> Permite abrir procedimientos desde otro programa aunque no se encuentre enlazado directamente.

> INCLUDE:
> Enlaza el programa que llama el procedimiento con el que lo contiene, permitiendo utilizarlo como si fuera un procedimiento propio.

# 3.2 Macros

En programación, una macro es un grupo de instrucciones que se asocian con un identificador, es decir, su nombre. Al utilizar una macro en un programa, se debe definir primero su nombre y especificar cuántos y qué tipo de parámetros se necesitan para ejecutarla. Luego, se puede invocar la macro en cualquier parte del programa.

La principal ventaja de las macros es que permiten escribir un conjunto de instrucciones que se pueden utilizar varias veces en diferentes partes del programa. Esto hace que el código sea más legible y fácil de mantener.

En ensamblador, las macros tienen una ventaja sobre los procedimientos, ya que permiten utilizar parámetros y realizar tareas que no se pueden realizar con los procedimientos. Esto hace que las macros sean más flexibles y adaptables a diferentes situaciones.

Las macros constan de tres partes que las definen:

**Declaración:**
El inicio de una macro se declara escribiendo el nombre que tendrá, seguido de la palabra reservada MACRO y opcionalmente, puede contener parámetros después.

**Cuerpo:**
Contiene todas las instrucciones que ejecutara la macro cuando sea llamada dentro del programa en ejecución.

**Fin:**
Toda macro debe terminar con la palabra reservada ENDM para indicar el fin de la misma.

Al igual que los procedimientos, las macros también pueden ser clasificadas en dos tipos: internas y externas. Sin embargo, ambos tipos son fáciles de utilizar.

Si se desea utilizar una macro externa en el programa, se puede utilizar la palabra reservada "Include" seguida del nombre del archivo de texto donde se encuentran guardadas las macros. Esto debe hacerse antes de incluir el código del programa.

Por ejemplo:

> Include Macro.txt: Se enlaza con el archivo Macro.txt.

> .model small: Declaración del tamaño del programa.

> .stack 64: Declaración de la pila.

> .Data: Inicio del segmento de datos.

> .Code: Inicio del segmento de código.

> Macro1: Se llama a la macro Macro1.

> .Exit: Inicio del segmento final.

> End: Fin del programa.