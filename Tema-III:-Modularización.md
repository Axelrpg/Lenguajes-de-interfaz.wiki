# 3.1 Procedimientos
Un procedimiento es un conjunto de instrucciones que realizan una tarea específica y se pueden acceder desde cualquier parte del programa. Los procedimientos se usan para agrupar instrucciones que se ejecutan repetidamente en un programa y evitar tener que reescribir el mismo código una y otra vez.

Los procedimientos pueden ser de diferentes longitudes y complejidades, y un programa puede contener varios de ellos. Para utilizar un procedimiento, es necesario definirlo y llamarlo. Al definir el procedimiento, se escriben las instrucciones que realizarán la tarea específica. Luego, al llamar al procedimiento, se transferirá el control al conjunto de instrucciones del procedimiento para que se ejecuten.

En el lenguaje ensamblador, los procedimientos se componen de cuatro partes principales. 

### Declaración del procedimiento
La primera es la declaración del procedimiento, donde se especifica el nombre y si es cercano o lejano. 

### Codigo del procedimiento
La segunda parte es el código del procedimiento, que contiene las instrucciones que se quieren utilizar. 

### Directiva de regreso
Luego viene la directiva de regreso, que se utiliza antes del final del procedimiento y regresa el control a la línea desde donde fue llamado el procedimiento. 

### Terminación del procedimiento
Por último, se utiliza la palabra reservada "endp" para terminar el procedimiento. 

El uso adecuado de estas partes es esencial para poder crear y utilizar procedimientos de manera efectiva en programas en ensamblador.

## Tipos de procedimientos
Existen dos tipos de procedimientos en ensamblador: los internos y los externos.

### Procedimientos internos
Los procedimientos internos, también conocidos como locales, son aquellos que se definen dentro del mismo archivo de programa que los llama. Para utilizarlos, se utiliza la instrucción "call" seguida del nombre del procedimiento deseado.

### Procedimientos externos
Por otro lado, los procedimientos externos son aquellos que se encuentran en archivos separados al programa que los llama, lo que los hace un poco más complejos de utilizar. Para hacerlo, es necesario incluir algunas instrucciones adicionales en el código, que permiten al programa encontrar y utilizar el procedimiento externo.

Algunos ejemplos son los siguientes:

PUBLIC:
Es necesario declarar como publico el procedimiento que se desea utilizar para que sea posible acceder a él desde otro programa.

EXTRN:
Permite abrir procedimientos desde otro programa aunque no se encuentre enlazado directamente.

INCLUDE:
Enlaza el programa que llama el procedimiento con el que lo contiene, permitiendo utilizarlo como si fuera un procedimiento propio.

Un ejemplo en codigo:

public imprime        →       Procedimiento dentro del primero archivo declarado como publico.

imprime proc far      →       Declaracion del procedimiento.

mov ah,09h            →       Código del procedimiento

int 21h

ret                   →       Directiva de regreso.

imprime endp          →       Fin del procedimiento.

extrn imprime:near    →       Se incluye el procedimiento externo imprime en el segundo archivo.

call imprime          →       Se llama al procedimiento como si fuera local.

# 3.2 - Macros
Una macro en ensamblador es un conjunto de instrucciones que se asocian a un nombre identificador. Al invocar la macro mediante su nombre, se ejecutan las instrucciones como una sola instrucción o macroinstrucción. La definición de la macro incluye su nombre, los parámetros que acepta y las instrucciones que contiene. A diferencia de los procedimientos, las macros pueden aceptar parámetros y se escriben una sola vez en el código, pudiendo ser utilizadas múltiples veces. En resumen, las macros son una herramienta útil en ensamblador para ejecutar tareas complejas y repetitivas de manera eficiente y con la posibilidad de personalizarlas mediante el uso de parámetros.

Una macro en ensamblador se divide en tres partes importantes: su declaración, su cuerpo y su finalización. 

### Declaración
En la declaración se define el nombre de la macro y, opcionalmente, los parámetros que pueda recibir. 

### Cuerpo
En el cuerpo es donde se escriben las instrucciones que ejecutará la macro cuando se llame desde el programa principal. 

### Fin
Finalmente, la macro debe ser cerrada con la palabra ENDM para indicar que ha terminado. Esto permite que se pueda utilizar la macro las veces que se necesite en el código, simplemente invocándola por su nombre y, en caso de ser necesario, pasando los parámetros correspondientes.

Al igual que los procedimientos, las macros también pueden ser externas o internas. Para utilizar una macro externa, simplemente se debe escribir la palabra "Include" seguida del nombre del archivo de texto donde se encuentran guardadas las macros, antes de escribir el código del programa que las va a utilizar. De esta manera, se pueden utilizar macros definidas en otros archivos sin tener que reescribir el código cada vez que se necesiten utilizar.

Por ejemplo:

Include Macro.txt        →         Se enlaza con el archivo Macro.txt.

.model small             →         Declaración del tamaño del programa.

.stack 64                →         Declaración de la pila.

.Data                    →         Inicio del segmento de datos.

.Code                    →         Inicio del segmento de código.

Macro1                   →         Se llama a la macro Macro1.

.Exit                    →         Inicio del segmento final.

End                      →         Fin del programa.