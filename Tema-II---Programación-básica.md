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