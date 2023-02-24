# 2.1 - Ensamblador (y ligador) a utilizar
El ensamblador es un lenguaje de programación de bajo nivel que se utiliza para interactuar con el hardware de una computadora. Cada procesador tiene su propio conjunto de instrucciones, por lo que se necesita un ensamblador específico. Algunos ejemplos son NASM, FASM y GAS. Aunque todos los ensambladores hacen lo mismo, pueden tener diferentes características.

## Clasificación de ensambladores

### Ensambladores Cruzados (Cross-Assembler)
Los ensambladores cruzados son herramientas que se usan en una computadora para generar programas que se ejecutarán en otras computadoras con procesadores diferentes. Esto permite desarrollar programas en una máquina más potente y con mayor soporte de hardware y programación, para luego ejecutarlos en sistemas especializados en tareas específicas.

### Ensambladores Residentes
Los ensambladores residentes son aquellos que permanecen en la memoria principal de la computadora y cargan el programa objeto para su ejecución. Esto permite comprobar inmediatamente el programa sin necesidad de transportarlo o usar programas simuladores. Sin embargo, pueden presentar problemas de espacio de memoria ya que ocupan espacio que no puede ser utilizado por el programador. Estos ensambladores son adecuados para pequeños sistemas de control y sencillos automatismos con microprocesadores. La ventaja es la ejecución inmediata del programa, pero la desventaja es que ocupan memoria principal junto al programa fuente y objeto.

### Macroensambladores
Los ensambladores que permiten el uso de macros se denominan "ensambladores con macros". Son programas robustos que pueden definir y manipular macroinstrucciones, lo que les otorga una mayor complejidad. A diferencia de los ensambladores residentes, estos no permanecen en memoria después de generar el programa objeto. La complejidad de estos programas puede variar según las posibilidades de definición y manipulación de las macroinstrucciones.

### Microensambladores
Los procesadores en las computadoras tienen un conjunto de instrucciones fijo que es interpretado de la misma manera. El programa que controla cómo se ejecutan estas instrucciones se llama microprograma y se usa un microensamblador para crearlo. Algunos procesadores pueden modificar su microprograma, y para hacerlo se utiliza un microensamblador.

### Ensambladores de una fase
Los ensambladores de un solo pase traducen una línea del programa fuente directamente a lenguaje máquina o la ejecutan como una pseudoinstrucción. Mientras lo hacen, también construyen una tabla de símbolos que incluye definiciones de variables y etiquetas. Estos ensambladores son simples y económicos, pero requieren que los símbolos se definan antes de que se usen para que las referencias a ellos en las instrucciones se traduzcan correctamente.

### Ensambladores de dos fases
Los ensambladores de dos fases se llaman así porque traducen el programa en dos etapas. En la primera etapa, leen el programa y construyen una tabla de símbolos. En la segunda etapa, vuelven a leer el programa y traducen todo, ya que conocen todos los símbolos y sus posiciones. Estos ensambladores son los más utilizados hoy en día.

# 2.2 - Ciclos numéricos
La arquitectura de los procesadores x86 usa segmentos de memoria para manejar la información, cada uno de 64kb. Esto se debe a que el tamaño máximo de un número que puede manejar el procesador es de 16 bits, lo que limita el acceso a solo 65536 localidades de memoria por registro. Para acceder a más memoria, la PC divide la memoria en segmentos de 65536 localidades cada uno y utiliza un registro para localizar cada segmento. Cada dirección de una casilla específica se forma con dos registros, lo que permite acceder a una gran cantidad de memoria. El ensamblador accede a los datos y las instrucciones a través de los registros DS, ES, SS y CS, tomando en cuenta la localización del segmento y la dirección del dato específico.

# 2.3 - Captura básica de cadenas
En el lenguaje ensamblador el tipo de dato cadena (string) no está definido, pero para fines de programación, una cadena es definida como un conjunto de localidades de memoria consecutivas que se reservan bajo el nombre de una variable.

## Instrucciones para el manejo de strings

### MOVSB
Mueve un byte desde una localidad de memoria hasta otra.

### MOVSW
Mueve una palabra desde una localidad de memoria hasta otra.

### LODS (cargar un byte o palabra)
Este programa en MASM carga el registro acumulador (AX o AL) con el valor de la localidad de memoria determinada por DS:SI y se incrementa tras la transferencia. En el ejemplo, capturamos una cadena en un vector y la imprimimos varias veces según la preferencia del usuario. Este programa sirve para aprender cómo usar vectores en MASM. Los vectores se pueden declarar con cualquier tipo de dato y longitud específica, utilizando la palabra reservada "dup".

# 2.4 - Comparación y prueba
La instrucción CMP se utiliza para comparar dos campos de datos, uno de los cuales está contenido en un registro. Por otro lado, la instrucción CMPS compara el contenido de una localidad de memoria, incrementando o disminuyendo los registros SI y DI según la bandera de dirección. CMPS también establece las banderas AF, CF, OF, PF, SF y ZF. Con un prefijo REP y una longitud en CX, CMPS puede comparar cadenas de cualquier longitud. Sin embargo, CMPS realiza una comparación alfanumérica según los valores ASCII. Hay derivaciones de CMPS, como CMPSB para comparar bytes, CMPSD para palabras dobles y CMPSW para palabras.

# 2.5 - Saltos
Los programas a menudo repiten una serie de pasos hasta cumplir un requisito específico y utilizan la instrucción JMP para transferir el control de forma incondicional. Sin embargo, un programa con muchos saltos puede ser lento. Por otro lado, la instrucción LOOP usa el registro CX para disminuir automáticamente 1 en cada iteración. Si el valor en CX es cero, el control pasa a la siguiente instrucción; de lo contrario, el control pasa a la dirección indicada. La distancia del salto debe ser corta, de -128 a +127 bytes. Si la operación excede este límite, el ensamblador envía un mensaje de error.

# 2.6 - Ciclos condicionales
# 2.7 - Incremento y decremento
# 2.8 - Captura de cadenas con formato
# 2.9 - Instrucciones aritméticas
# 2.10 - Manipulación de la pila
# 2.11 - Obtención de cadena con representación decimal
# 2.12 - Instrucciones lógicas
# 2.13 - Desplazamiento y rotación
# 2.14 - Obtención de una cadena con la representación hexadecimal
# 2.15 - Captura y almacenamiento de datos numéricos
# 2.16 - Operaciones básicas sobre archivos de disco

# Práctica #1 - Medio sumador en Minecraft utilizando compuertas lógicas básicas
## Resumen
Se creó un sumador utilizando compuertas lógicas en Minecraft mediante la utilización de redstone y antorchas del mismo material, y se verificó que funcionara correctamente mediante una tabla de verdad.

## Objetivo
En esta actividad se busca entender cómo funcionan las compuertas lógicas mediante la construcción de un medio sumador utilizando Minecraft.

## Introducción
En la práctica se construirá un circuito electrónico llamado medio sumador en Minecraft, el cual es capaz de sumar dos números binarios y proporcionar el resultado y un valor de acarreo. Este tipo de sumador utiliza una puerta lógica XOR y una puerta lógica AND para llevar a cabo su función. Es importante destacar que esta práctica permitirá comprender mejor el funcionamiento de los sumadores y sus componentes.

## Metodología
### Compuerta XOR:
La compuerta XOR (también conocida como OR exclusivo) es una compuerta lógica que produce una salida verdadera (1) si sus dos entradas son diferentes entre sí. Si las entradas son iguales, la salida será falsa (0). En otras palabras, la compuerta XOR devuelve 1 si y solo si hay una entrada de 1, pero no ambas entradas de 1. La representación común de la compuerta XOR es con el símbolo ⊕.
![XOR](https://user-images.githubusercontent.com/111660292/221292510-e7f6bb9c-e0b2-4674-bf5f-bfb9ce15852a.png)

### Compuerta AND:
La compuerta AND es una compuerta lógica que produce una salida verdadera (1) solo si todas sus entradas son verdaderas (1). Si alguna de las entradas es falsa (0), la salida será falsa (0). En otras palabras, la compuerta AND devuelve 1 solo si todas las entradas son 1. La representación común de la compuerta AND es con el símbolo ∧.

Para construir un medio sumador en Minecraft, se necesitan materiales como polvo de redstone, repetidores de redstone, antorchas de redstone, bloques de cualquier tipo, una compuerta XOR y una compuerta AND. Una vez que se construyen las compuertas, se pueden simular las entradas de 1's y 0's utilizando palancas. Al introducir los valores, se pueden observar las salidas "sum" y "carry" mediante componentes de salida como un pistón y lámparas de redstone. De acuerdo con la tabla de verdad, la lampara en la suma se activará si al menos una de las entradas es 1, mientras que la lámpara de redstone del acarreo solo se activará si ambas entradas son 1. Si las entradas son 0, ninguna de las salidas cambiará. La explicación del funcionamiento es fácil de seguir utilizando la tabla de verdad.
![AND](https://user-images.githubusercontent.com/111660292/221292590-91aed437-9a0b-4506-ba76-ec9d62d87835.png)

## Resultados
![2023-02-24_15 04 33](https://user-images.githubusercontent.com/111660292/221292374-d3ae99fd-5db3-4bc6-9376-13a0222892d2.png)

## Análisis
La práctica fue exitosa al verificar que el medio sumador funcionaba correctamente siguiendo la tabla de verdad correspondiente. Por lo tanto, se puede concluir que se aplicaron adecuadamente las compuertas lógicas utilizadas en la construcción del circuito.

## Conclusiones
Realizar la práctica de simulación de circuitos electrónicos en Minecraft fue muy interesante y útil para comprender mejor el funcionamiento de estos componentes. En mi opinión, es más fácil entender su operación al verlos en acción, en lugar de solo leer la teoría. Aunque la práctica tuvo cierta complejidad, ya que nunca había utilizado redstone para tareas tan complejas, fue divertido y desafiante. En general, considero que fue una experiencia positiva.

## Referencias
* "Half Adder and Full Adder Circuits" de Electronics Hub: https://www.electronicshub.org/half-adder-and-full-adder-circuits/
* "Digital Logic - Half Adder" de Tutorials Point: https://www.tutorialspoint.com/Digital-Logic/Half-Adder
* "The Half Adder" de All About Circuits: https://www.allaboutcircuits.com/textbook/digital/chpt-8/half-adder/

# Práctica #2 - Hola mundo en Ensamblador
## Resumen
En esta práctica se profundiza en el conocimiento del funcionamiento del programa "Hola mundo" en Ensamblador, desglosando cada línea de código para comprender detalladamente su funcionamiento y los motivos detrás de cada instrucción utilizada.

## Objetivo
En esta práctica se busca comprender el funcionamiento de los registros y otros comandos fundamentales del lenguaje ensamblador, utilizando como ejemplo la creación del programa "Hola mundo". El objetivo es analizar detalladamente cada línea de código para entender mejor el propósito de cada instrucción.

## Introducción
En la segunda práctica, nos enfocaremos en el estudio detallado de la sintaxis básica del lenguaje Ensamblador, para lo cual crearemos un programa que imprimirá "Hola mundo" en la pantalla de la computadora. Durante el desarrollo de la práctica, se analizarán minuciosamente los registros que se utilizarán y se explicará el significado de cada instrucción o línea de código completa del programa.

## Metodología
En la sección ".data" de un programa en Ensamblador se definen los datos y variables a utilizar. En este caso, se declara una cadena de caracteres llamada "msg" que contiene el mensaje "Hola mundo" y un carácter de salto de línea. 

La sección ".text" contiene el código principal del programa y es donde se llevan a cabo las operaciones que realiza el programa, como imprimir en pantalla. La etiqueta "_start" indica el punto de entrada del programa y se establecen los valores de los registros "edx", "ecx" y "ebx". "edx" se establece en la longitud de la cadena "msg", "ecx" se establece en la dirección de la cadena y "ebx" en 1 para indicar la salida estándar. 

Las instrucciones "mov eax,4" y "int 0x80" realizan la llamada del sistema para escribir la cadena en la salida estándar, mientras que la instrucción "mov eax,1" y "int 0x80" hacen la llamada del sistema para salir del programa.

## Resultados

## Análisis
En esta práctica logramos el objetivo de imprimir en la pantalla el mensaje "Hola mundo", que es un ejemplo clásico en el mundo de la programación. Además, al analizar línea por línea el código en Ensamblador utilizado para este propósito, logramos comprender mejor el funcionamiento de los registros, que son fundamentales en este lenguaje de programación.

## Conclusiones
En esta práctica hemos profundizado en nuestro conocimiento del lenguaje ensamblador, gracias a una explicación detallada y documentación útil. A través de nuestro análisis minucioso, pudimos comprender mejor los registros que se utilizan en ensamblador, así como la importancia de ciertas líneas de código, como la que se utiliza para la salida del programa. En general, hemos fortalecido nuestra comprensión y habilidades en ensamblador a través de esta práctica.

## Referencias
* "Hello, World!" program in assembly language: https://en.wikipedia.org/wiki/%22Hello,_World!%22_program#Assembly_language
* "Hello, World!" in x86 assembly: https://cs.lmu.edu/~ray/notes/x86assembly/

# Práctica #3 - Suma en Ensamblador
# Práctica #4 - Resta en Ensamblador
# Práctica #5 - Multiplicación en Ensamblador
# Práctica #6 - División en Ensamblador
## Resumen
En esta práctica, se hizo uso de operadores aritméticos para realizar una operación matemática específica que en este caso fue una división entre dos números.

## Objetivo
En esta práctica, hemos explorado el uso del comando "div" en Ensamblador para realizar operaciones matemáticas, específicamente una división entre dos números. Además, se ha profundizado en la comprensión de cómo se realizan estas operaciones utilizando el lenguaje ensamblador.

## Introducción
En esta práctica, vamos a crear un programa en lenguaje ensamblador que permita la división de dos números y muestre el resultado obtenido en la pantalla. Para ello, se utilizarán las instrucciones específicas de ensamblador, como la "div", que es la encargada de realizar la operación de división, así como también se explorará la forma en que se pueden mostrar los resultados obtenidos en la consola. En resumen, se trabajará en el desarrollo de habilidades en programación en ensamblador para la realización de operaciones aritméticas más complejas.

## Metodología
En esta práctica utilizamos la sección .bss para reservar un byte en memoria para nuestra variable de resultado. En la sección principal del código, iniciamos el punto de entrada _start con instrucciones mov para establecer los valores iniciales de los registros bx, dx y ax en 2, 0 y 8 respectivamente. Es importante mencionar que al asignar un valor de 0 al registro dx, este se borra. Luego, utilizamos la función div para realizar la operación de división entre los valores almacenados en ax y bx, que en este caso son 8 y 4, respectivamente. El resultado de la división, que es 4, se almacena en el registro ax. A continuación, sumamos 48 al resultado para convertirlo a su representación ASCII correcta, de lo contrario se imprimiría un valor completamente diferente en la consola. Luego, movemos el resultado del registro ax a la variable de resultado correspondiente utilizando otra instrucción mov. Finalmente, hacemos las interrupciones del sistema necesarias para imprimir el resultado en la consola y terminar la ejecución del programa.

## Resultados
Es importante destacar que durante el proceso de desarrollo se intentaron diferentes enfoques para agregar un salto de línea al resultado final, sin embargo, cada uno de ellos resultó en errores que impedían la correcta compilación del código. Ante esta situación, se decidió dejar el programa sin el salto de línea y enfocarse en lograr el objetivo principal, que era realizar la división entre dos números y mostrar el resultado en la consola.

## Análisis
El programa en Ensamblador que realizamos logró cumplir su objetivo y se imprimió en la consola el resultado esperado, que en este caso fue un 4. Aunque se intentaron diferentes métodos para incluir un salto de línea, finalmente se optó por dejarlo sin él debido a que generaba errores al momento de ensamblar el código. En general, la práctica no presentó mayores complicaciones y se logró realizar la división entre dos números.

## Conclusiones
La práctica resultó bastante sencilla, pues sólo se trató de dividir dos números enteros para obtener un resultado también entero. La dificultad se presentó al intentar hacer un salto de línea, ya que al realizar modificaciones al código, éste fallaba al ensamblarlo. Sin embargo, a pesar de esta dificultad, se logró cumplir con el objetivo de la práctica. En mi opinión personal, el proceso resultó satisfactorio.

## Referencias
Maldonado, G., & Perfil, V. T. M. (s. f.). 1. División en lenguaje ensamblador. https://linterfazgmo.blogspot.com/2019/02/1-division.html