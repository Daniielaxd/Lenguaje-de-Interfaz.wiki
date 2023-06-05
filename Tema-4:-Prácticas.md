# Práctica No. 1

## Resumen
El programa en lenguaje ensamblador proporcionado es imprimir texto en la salida estándar con formatos y colores específicos en la terminal. Para lograr esto, utiliza una macro llamada "imprime" que se encarga de configurar los registros necesarios y realizar las llamadas al sistema adecuadas para imprimir el texto en pantalla. Además, el programa define datos estáticos como cadenas de texto y códigos de control de escape, los cuales se utilizan para personalizar la apariencia del texto impreso. Con esta combinación de configuración de registros, llamadas al sistema y datos estáticos, se logra el objetivo de imprimir texto con formatos y colores personalizados en la terminal.

## Objetivo
Para realizar impresiones en la salida estándar aplicando formatos y colores específicos en la terminal, puedes utilizar códigos de control de escape ANSI. Estos códigos permiten controlar la apariencia del texto impreso, como el color de fondo y de fuente, la intensidad, el subrayado, entre otros. 

## Introducción
El programa provisto se centra en la impresión personalizada de texto en la salida estándar, utilizando códigos de control de escape para aplicar formatos y colores específicos en la terminal. Mediante una combinación de instrucciones y macros, el programa ajusta los registros necesarios y realiza llamadas al sistema con el objetivo de obtener el resultado deseado.

A continuación, te mostraré algunos ejemplos de códigos de control de escape comunes:

- Cambiar el color del texto:
  "\033[31m" para texto rojo
  "\033[32m" para texto verde
  "\033[33m" para texto amarillo
  "\033[34m" para texto azul
  "\033[35m" para texto magenta
  "\033[36m" para texto cian
  "\033[37m" para texto blanco

- Cambiar el color de fondo:
  "\033[41m" para fondo rojo
  "\033[42m" para fondo verde
  "\033[43m" para fondo amarillo
  "\033[44m" para fondo azul
  "\033[45m" para fondo magenta
  "\033[46m" para fondo cian
  "\033[47m" para fondo blanco

- Establecer estilo:
  "\033[1m" para texto en negrita
  "\033[4m" para texto subrayado
  "\033[7m" para texto invertido (cambio de color de fondo y fuente)

- Restaurar configuración por defecto:
  "\033[0m"

Puedes utilizar estos códigos en tus impresiones en la salida estándar para aplicar los formatos y colores deseados. Por ejemplo:

print("\033[31mTexto rojo")
print("\033[42mTexto con fondo verde")
print("\033[1mTexto en negrita")
print("\033[0mTexto con configuración por defecto")

Recuerda que la disponibilidad y el soporte de los códigos de control de escape ANSI pueden variar según la terminal o el entorno en el que estés trabajando.

## Metodología

![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/6f4c9ec4-6ea1-4f71-a0f3-d94405077a94)
![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/608bc2c1-e8df-47c6-912e-1ab7a67b9e90)


### Definición de una macro:

```
%macro imprime 2
    mov eax, 4
    mov ebx, 1
    mov ecx, %1
    mov edx, %2
    int 0x80
%endmacro
```

La macro "imprime" se define con dos argumentos. Su propósito es imprimir una cadena de texto en la salida estándar. Los valores de los argumentos se utilizan para configurar los registros necesarios antes de llamar a la interrupción del sistema "int 0x80" y realizar la impresión del texto.


### Definición de secciones de datos:

```
section .data
    texto db "----------texto----------"
    lontexto equ $-texto

    codigo db 0x1b, "[33;46m",0x1b,"[2j",0x1b,"[5;20f"
    loncodigo equ $-codigo

    codigo2 db 0x1b, "[33;46m"
    loncodigo2 equ $-codigo2
```
En esta sección se definen datos estáticos utilizados en el programa. Esto incluye cadenas de texto y códigos de control de escape que alteran el formato y color de la salida en la terminal.

La cadena de texto "texto" contiene el texto a imprimir.
La variable "lontexto" calcula la longitud de la cadena "texto".
"codigo" y "codigo2" son códigos de control de escape que modifican el formato y color de la salida.
"loncodigo" y "loncodigo2" calculan la longitud de los códigos de control de escape.

### Definición de la sección de texto y punto de entrada:

```
section .text
    global _start

_start:
```
Se define la sección de texto y se establece el punto de entrada del programa en la etiqueta "_start".


### Llamadas a la macro "imprime":

```
imprime codigo, loncodigo
imprime texto, lontexto
imprime codigo2, loncodigo2
imprime texto, lontexto
```
Las llamadas a la macro "imprime" se realizan con diferentes argumentos para imprimir el código de control de escape, el texto y nuevamente los códigos de control de escape.


### Terminación del programa:

```
mov eax, 1
mov ebx, 0
int 0x80
```
Estas instrucciones configuran los registros para realizar una llamada al sistema que finaliza el programa. La interrupción "int 0x80" con los valores adecuados en los registros provoca la terminación del programa.

## Resultados
![image](https://github.com/Daniielaxd/Lenguaje-de-Interfaz/assets/80478340/3db66ac9-5f29-445b-bd6d-f734f832e39f)

## Análisis

El programa tiene la función de imprimir texto en la salida estándar de forma personalizada, aplicando formatos y colores específicos para lograr una presentación visualmente atractiva en la terminal. A través de la utilización de códigos de control de escape y la configuración adecuada de registros, se logra modificar el formato y color del texto impreso. Esto permite crear una presentación visualmente agradable y adaptada a las necesidades del programa.

## Conclusiones

El programa demostrado exhibe la capacidad de personalizar y controlar la impresión de texto en la terminal utilizando códigos de control de escape. A través del uso de macros y llamadas al sistema, se logra cambiar el formato y el color del texto impreso, brindando una experiencia visualmente atractiva. Este enfoque de programación de bajo nivel ofrece precisión y flexibilidad, lo cual resulta útil en diversas aplicaciones, como interfaces de usuario basadas en la terminal, presentaciones gráficas y visualización de datos.


