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

```ARG Buffer:DWORD,

Start:WORD

NumSect:WORD

Drive:BYTE= ArgLen         →          Inicializar el búfer.

push bp                    →           Almacenar en la pila.

mov bp, sp                 →          Almacenar el valor de bp.

push bx                    →          Permitir acceso a los argumentos.

push cx                    →           Guardar los registros.

push dx                    →           Guardar los registros.

push ds                    →           Guardar los registros.

mov al, Drive              →           Mover el valor de Drive a al.

mov cx, NumSect            →        Mover el valor de NumSect a cx.

mov dx, Start              →          Mover el valor de Start a dx.

lds bx, Buffer             →           Prepararse para la lectura.

int 25h                    →          Ejecutar la Interrupción 25h para realizar la lectura absoluta.

pop bx                     →           Quitar de la pila el valor de bx.

pop ds                     →          Quitar de la pila el valor de ds.

pop dx                     →           Recuperar los registros.

pop cx                     →          Recuperar los registros.

pop bx                     →          Recuperar los registros.

pop bp                     →           Recuperar los registros.

ret ArgLen                 →           Directiva de retorno.

_AbsoluteRead ENDP         →          Fin del procedimiento _AbsoluteRead`
```
 


**Escritura Absoluta (_AbsoluteWrite):**

Este procedimiento se utiliza para transferir el contenido del búfer especificado a uno o más sectores del disco, accediendo directamente a los sectores lógicos. En caso de producirse un error, se activa el bit de acarreo y AX contiene el código de error.

_AbsoluteWrite PROC NEAR

```ARG Buffer:DWORD, Start:WORD, NumSect:WORD, Drive:BYTE= ArgLen    à           Inicializar el búfer.

push bp                 →          Almacenar en la pila.

mov bp, sp              →          Almacenar el valor de bp.

push bx                 →           Permitir acceso a los argumentos.

push cx                 →         Guardar los registros.

push dx                 →          Guardar los registros.

push ds                 →           Guardar los registros.

mov al, Drive           →          Mover el valor de Drive a al.

mov cx, NumSect         →          Mover el valor de NumSect a cx.

mov dx, Start           →          Mover el valor de Start a dx.

lds bx, Buffer          →          Prepararse para la escritura.

int 26h                 →          Ejecutar la Interrupción 26h para realizar la escritura absoluta.

pop bx                  →          Quitar de la pila el valor de bx.

pop ds                  →          Quitar de la pila el valor de ds.

pop dx                  →          Recuperar los registros.

pop cx                  →           Recuperar los registros.

pop bx                  →          Recuperar los registros.

pop bp                  →          Recuperar los registros.

ret ArgLen              →           Directiva de retorno.

_AbsoluteWrite ENDP     →          Fin del procedimiento _AbsoluteWrite`
```
 


**Espacio Libre en Disco (_FreeDiskSpace):**

Este procedimiento devuelve en DX:AX el espacio libre en el disco, expresado en kilobytes. En caso de producirse un error, se activa el bit de acarreo.

_FreeDiskSpace PROC NEAR
```ARG Drive:BYTE= ArgLen    →    Inicializar.

push bp                   →    Mover bp a la pila.

mov bp, sp                →    Guardar bp.

push bx                   →    Permitir acceso a los argumentos.

push cx                   →    Guardar los registros.

mov ah, 36h               →    Cargar el servicio 36h en el registro ah.

mov dl, Drive             →    Prepararse para la ejecución.

int 21h                   →    Ejecutar el servicio 36h de la interrupción 21h.

mul cx                    →    Multiplicar por el valor en cx.

mov cx, 1024              →    Asignar 1024 a cx.

div cx                    →    Dividir entre cx para obtener el resultado en kilobytes.

mul bx                    →    Obtener el espacio libre.

pop cx                    →    Quitar cx de la pila.

pop bx                    →    Recuperar los registros.

pop bp                    →    Recuperar los registros.


ret ArgLen                →    Directiva de retorno.

_FreeDiskSpace            →    Fin del procedimiento.
```

# 4.3 Programación del puerto serial

En la programación del puerto serial, se puede utilizar el lenguaje ensamblador para facilitar el intercambio de datos. Para ello, se puede recurrir a la interrupción 14H de la ROM-BIOS, que ofrece servicios para configurar, leer, escribir y obtener información sobre el estado del puerto serial. Cada una de estas opciones se selecciona mediante el registro AH.

![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/beb3b12b-1920-4c9b-82ce-2d6cefb71006)

En todos los casos, es necesario establecer el número del puerto serial en el registro DX. El primer puerto, COM1, se especifica como 00h.

Para configurar o inicializar el puerto serial, se utiliza el servicio 00 de la interrupción. En este caso, se colocan los valores equivalentes a los parámetros en el registro AL, como se muestra en las tablas 4.3.2 a 4.3.6. Utilizando este método, es posible establecer frecuencias de transmisión que van desde 110 hasta 9600 baudios.

![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/4bdbd10a-15c1-4466-b3b4-91eb3bdebdbf) 
![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/dede869f-ece2-4bda-90dd-31779cc11d85)

![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/2379545c-c4a2-49d4-be10-79a6aefa467d)
![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/138a954e-77e2-4dd2-b7e8-e8e9f15fec6c)
![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/97f6b621-8a2f-4a0e-a382-6c5ed7d4061b)

Para utilizar correctamente el puerto serial, es necesario conocer el significado de cada uno de sus bits, los cuales se pueden ver en la figura.

![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/c862d2b7-7fb7-4f16-8917-e50204ee7c0b)

A continuación se muestra un ejemplo de un programa en lenguaje ensamblador que configura el puerto serial para una velocidad de transmisión de 1200 baudios, sin bit de paridad, sin bit de parada y 8 bits de datos:

```assembly
mov ah, 0    ; Servicio 00 de INT 14h: inicializar el puerto
mov al, 83   ; Configuración: 1200 baudios, sin paridad, sin bit de parada, 8 bits de datos
mov dx, 00   ; Seleccionar el puerto COM1
int 14       ; Interrupción del BIOS para configurar el puerto serial

mov ah, 4Ch  ; Servicio 4Ch de INT 21h: terminar el programa
int 21       ; Interrupción del DOS para finalizar el programa
```

Este programa utiliza las instrucciones de lenguaje ensamblador para cargar los valores apropiados en los registros AH, AL y DX. Luego, se realiza una llamada a la interrupción 14h para configurar el puerto serial según la configuración deseada. Finalmente, se utiliza la interrupción 21h para terminar el programa.

# 4.4 Programación del puerto paralelo.

Es necesario saber que antes de utilizarlo, que el puerto paralelo se compone de los siguientes tipos de pines:

**De estado:**

Dan información al sistema al igual que el de control.

**De datos:**

Que son los más importantes, ya que por estos sale información crucial, la cual es la que se utiliza para mostrar las salidas de datos.

Cada uno de los pines del puerto paralelo cuenta con un identificador y una función como se puede ver en la figura siguiente.
![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/fe74e08a-a12e-42e7-abca-85520f4c07e0)

En lenguaje ensamblador, se pueden utilizar las instrucciones IN y OUT para leer y escribir datos en el puerto paralelo. En ambos casos, el registro AL desempeña un papel activo en la instrucción, ya sea como fuente (en operaciones de escritura) o como destino (en operaciones de lectura) del dato. A continuación, se muestran ejemplos de cómo se utilizan estas instrucciones:

Escribir datos en el puerto paralelo:
```assembly
out dx, al
```
Esta instrucción toma el contenido del registro AL y lo envía al puerto especificado en el registro DX. Se utiliza para enviar datos desde la computadora al dispositivo conectado al puerto paralelo.

Leer datos desde el puerto paralelo:
```assembly
in al, dx
```
Esta instrucción lee el contenido del puerto especificado en el registro DX y lo guarda en el registro AL. Se utiliza para recibir datos del dispositivo conectado al puerto paralelo hacia la computadora.

Es importante tener en cuenta que el número de puerto al que se realiza la transferencia de datos debe estar especificado en el registro DX. Sin embargo, en casos en los que el número de puerto es menor a 255 (FFh), la instrucción puede señalar directamente el puerto sin necesidad de utilizar el registro DX.

La utilización del puerto paralelo en lenguaje ensamblador, en comparación con otras opciones de entrada y salida de datos, se considera más sencilla. Esto se debe a que las instrucciones IN y OUT permiten una comunicación directa y simple entre la computadora y los dispositivos conectados al puerto paralelo.

# 4.5 Programación hibrida.

La programación hibrida consiste en mezclar lenguaje ensamblador con lenguajes de alto nivel, creando programas que aprovechen las ventajas de cada uno de estos, con el fin de que sean mas rápidos y eficientes.

Para el siguiente ejemplo se utilizara lenguaje ensamblador y Turbo Pascal, el cual tiene compatibilidad directa con Turbo Ensamblador.

Turbo Pascal permite escribir procedimientos y funciones en código ensamblador e incluirlas como parte de programas escritos en Pascal, para lo cual utiliza dos palabras reservadas: Assembler y Asm.

Assembler permite indicarle a Turbo Pascal que la rutina o procedimiento que se está escribiendo está escrita en código ensamblador.

Ejemplo:

```Procedure Limpia_Pantalla;      →             Declaracion del procedimiento en Pascal.

Assembler;                      →             Instrucción que indica que el código estará escrito en ensamblador.                                                                                    

AsmMov AX,0600h                 →            Mover 0600h al registro AX.

Int 10h                         →             Iniciar servicio 06h de la interrupción 10h, es decir, limpiar pantalla.                                                                                          

End                             →            Fin del procedimiento.
```

El código del ejemplo anterior está escrito para Turbo Pascal, a pesar de que parece ser un programa de ensamblador.

# 4.6 Programación del puerto USB.

El Bus Universal en Serie (USB) es un estándar industrial que define los cables, conectores y protocolos utilizados para la conexión, comunicación y suministro de energía a dispositivos y periféricos. Fue desarrollado por empresas con el objetivo de unificar la forma de conectar periféricos a los equipos. Aunque la versión 1.0 del estándar se publicó en 1996, no fue hasta la especificación 1.1 en 1998 que se comenzó a utilizar ampliamente.

La programación en ensamblador del puerto USB tiene como principales objetivos optimizar el rendimiento de los periféricos y aprovechar al máximo sus capacidades, además de permitir la creación de nuevos dispositivos. El puerto USB se puede utilizar para trabajar con dispositivos externos.