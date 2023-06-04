# 4.1 El almacenamiento temporal de video en modo texto

Un buffer de video en modo texto es un espacio de memoria destinado a almacenar temporalmente información. En este caso, se utiliza para guardar datos mientras se espera que sean procesados. Un ejemplo común de uso de un buffer es en el streaming, que es la reproducción de audio o video sin necesidad de descargarlo completamente en el dispositivo utilizado. El buffer de video en modo texto evita interrupciones en la reproducción debido a problemas de ancho de banda.

En el modo texto, la pantalla muestra el contenido utilizando caracteres en lugar de píxeles individuales. La pantalla se representa como un plano compuesto por celdas de caracteres, cada una de las cuales almacena un carácter para mostrarlo. Por lo general, se utilizan los caracteres ASCII para representar el contenido en modo texto. Durante la década de 1970, el modo texto se popularizó con la expansión de las terminales de texto orientadas a video, convirtiéndose en el estándar.

El uso del modo texto en lugar de gráficos permite un consumo de memoria más bajo, una manipulación de la pantalla más rápida y requisitos de ancho de banda más reducidos en situaciones de uso remoto. Sin embargo, tiene la desventaja de estar limitado a los caracteres predefinidos disponibles, lo que restringe su uso.

En el lenguaje ensamblador, se utiliza el modo texto para mostrar información en pantalla. Aunque puede ser muy eficiente en cuanto al manejo de recursos, no permite interfaces de usuario amigables.

# 4.2 Acceso a discos en lenguaje ensamblador

Acceder a discos desde el lenguaje ensamblador es un proceso complejo que requiere comprender varios conceptos.

En primer lugar, para escribir o leer en un disco, se deben realizar operaciones en bloques de bytes en lugar de byte por byte. Esto se debe a que el acceso implica movimientos mecánicos del disco y la información se almacena en sectores. El acceso a disco no es realizado directamente por la Unidad Central de Procesamiento (UCP); en cambio, la UCP envía comandos a la interfaz que controla la unidad de disco. Esta interfaz se encarga de leer o escribir información desde o hacia el área de acceso directo a memoria o DMA (Direct Memory Access), que es un espacio de memoria especial para estos procesos.

En segundo lugar, es importante comprender la estructura física de un disco de almacenamiento. Los discos están compuestos por discos llamados caras, que se dividen en anillos concéntricos llamados pistas (tracks). Cada pista se divide en un número determinado de sectores, que son divisiones de las pistas.

![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/c506f694-66c7-42c1-a8c4-8743cd878821)

Aquí tienes los textos con otras palabras:


**Lectura Absoluta (_AbsoluteRead):**

Este procedimiento se utiliza para transferir el contenido de uno o más sectores del disco al búfer especificado, accediendo directamente a los sectores lógicos. En caso de producirse un error, se activa el bit de acarreo y AX contiene el código de error.

_AbsoluteRead PROC NEAR

`ARG Buffer:DWORD,`
`Start:WORD, NumSect:WORD,`

`Drive:BYTE= ArgLen         →          Inicializar el búfer.`

`push bp                    →           Almacenar en la pila.`

`mov bp, sp                 →          Almacenar el valor de bp.`

`push bx                    →          Permitir acceso a los argumentos.`

`push cx                    →           Guardar los registros.`

`push dx                    →           Guardar los registros.`

`push ds                    →           Guardar los registros.`

`mov al, Drive              →           Mover el valor de Drive a al.`

`mov cx, NumSect            →        Mover el valor de NumSect a cx.`

`mov dx, Start              →          Mover el valor de Start a dx.`

`lds bx, Buffer             →           Prepararse para la lectura.`

`int 25h                    →          Ejecutar la Interrupción 25h para realizar la lectura absoluta.`

`pop bx                     →           Quitar de la pila el valor de bx.`

`pop ds                     →          Quitar de la pila el valor de ds.`

`pop dx                     →           Recuperar los registros.`

`pop cx                     →          Recuperar los registros.`

`pop bx                     →          Recuperar los registros.`

`pop bp                     →           Recuperar los registros.`

`ret ArgLen                 →           Directiva de retorno.`

`_AbsoluteRead ENDP         →          Fin del procedimiento _AbsoluteRead`

 


**Escritura Absoluta (_AbsoluteWrite):**

Este procedimiento se utiliza para transferir el contenido del búfer especificado a uno o más sectores del disco, accediendo directamente a los sectores lógicos. En caso de producirse un error, se activa el bit de acarreo y AX contiene el código de error.

`_AbsoluteWrite PROC NEAR`

``ARG Buffer:DWORD, Start:WORD, NumSect:WORD, Drive:BYTE= ArgLen    à           Inicializar el búfer.``

``push bp                 →          Almacenar en la pila.``

``mov bp, sp              →          Almacenar el valor de bp.``

``push bx                 →           Permitir acceso a los argumentos.``

``push cx                 →         Guardar los registros.``

``push dx                 →          Guardar los registros.``

``push ds                 →           Guardar los registros.``

``mov al, Drive           →          Mover el valor de Drive a al.``

``mov cx, NumSect         →          Mover el valor de NumSect a cx.``

``mov dx, Start           →          Mover el valor de Start a dx.``

``lds bx, Buffer          →          Prepararse para la escritura.``

``int 26h                 →          Ejecutar la Interrupción 26h para realizar la escritura absoluta.``

``pop bx                  →          Quitar de la pila el valor de bx.``

``pop ds                  →          Quitar de la pila el valor de ds.``

``pop dx                  →          Recuperar los registros.``

`pop cx                  →           Recuperar los registros.`

`pop bx                  →          Recuperar los registros.`

``pop bp                  →          Recuperar los registros.``

``ret ArgLen              →           Directiva de retorno.``

``_AbsoluteWrite ENDP     →          Fin del``

 `procedimiento _AbsoluteWrite`

 


**Espacio Libre en Disco (_FreeDiskSpace):**

Este procedimiento devuelve en DX:AX el espacio libre en el disco, expresado en kilobytes. En caso de producirse un error, se activa el bit de acarreo.

`_FreeDiskSpace PROC NEAR`

`ARG Drive:BYTE= ArgLen    →    Inicializar.`

`push bp                   →    Mover bp a la pila.`

`mov bp, sp                →    Guardar bp.`

`push bx                   →    Permitir acceso a los argumentos.`

`push cx                   →    Guardar los registros.`

`mov ah, 36h               →    Cargar el servicio 36h en el registro ah.`

`mov dl, Drive             →    Prepararse para la ejecución.`

`int 21h                   →    Ejecutar el servicio 36h de la interrupción 21h.`

`mul cx                    →    Multiplicar por el valor en cx.`

`mov cx, 1024              →    Asignar 1024 a cx.`

`div cx                    →    Dividir entre cx para obtener el resultado en kilobytes.`

`mul bx                    →    Obtener el espacio libre.`

`pop cx                    →    Quitar cx de la pila.`

`pop bx                    →    Recuperar los registros.`

`pop bp                    →    Recuperar los registros.`

`ret ArgLen                →    Directiva de retorno.`

`_FreeDiskSpace            →    Fin del procedimiento.`

