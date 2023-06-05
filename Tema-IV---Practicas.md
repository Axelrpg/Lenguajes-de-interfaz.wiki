# 4.1 - El buffer de video en modo texto
Un buffer es un área de memoria que se utiliza para almacenar temporalmente datos mientras esperan ser procesados. Es como un espacio de espera donde se guardan los datos antes de ser utilizados. Un ejemplo común de buffer es el streaming, donde se almacena temporalmente audio o video antes de reproducirlo, lo cual evita interrupciones en la reproducción causadas por problemas de ancho de banda.

El modo texto es una forma de representar la información en la pantalla utilizando caracteres en lugar de píxeles individuales. La pantalla se divide en celdas que contienen caracteres y cada celda muestra un carácter específico. Generalmente, los caracteres disponibles en el modo texto son los caracteres ASCII. El modo texto se popularizó en los años 70 cuando las terminales de video se volvieron más comunes.

El modo texto tiene ventajas como un menor consumo de memoria, una manipulación de pantalla más rápida y requisitos de ancho de banda más bajos en aplicaciones remotas. Sin embargo, una limitación importante es que solo se pueden mostrar los caracteres predefinidos, lo que puede ser restrictivo en términos de diseño visual.

El lenguaje ensamblador utiliza el modo texto para mostrar información en la pantalla. Si bien puede ser eficiente en el uso de recursos, no permite crear interfaces de usuario amigables y visualmente atractivas.

# 4.2 - Acceso a discos en lenguaje ensamblador
El acceso a discos desde el lenguaje ensamblador puede ser complicado y requiere comprender varios conceptos importantes.

En primer lugar, es necesario tener en cuenta que el acceso a un disco se realiza en bloques de bytes en lugar de operar byte por byte. Esto se debe a que acceder al disco implica movimientos mecánicos y la información se almacena en sectores. El proceso de acceso a disco no es llevado a cabo directamente por la Unidad Central de Procesamiento (UCP), sino que la UCP envía comandos a la interfaz de la unidad de disco, la cual se encarga de leer o escribir información desde el área de acceso directo a memoria o mediante DMA (Acceso Directo a Memoria), que es un espacio especial de memoria para estos procesos.

El segundo concepto importante es la estructura física de un disco de almacenamiento. Los discos consisten en discos físicos llamados caras, que se dividen en anillos concéntricos conocidos como pistas (tracks). Cada pista está subdividida en un número determinado de sectores, que son divisiones más pequeñas dentro de las pistas.

A continuación, se presentan tres formas de utilizar el acceso a discos: lectura, escritura y cálculo del espacio libre en un disco.

![image](https://github.com/Axelrpg/Lenguajes-de-interfaz/assets/111660292/99923a72-71e1-481c-b95e-0863207a5eb8)

## AbsoluteRead
Transfiere el contenido de uno o mas sectores del disco al buffer especificado, accesando directamente a los sectores lógicos. En caso de error, se enciende el bit de acarreo y AX contiene el código de error.

`_AbsoluteRead PROC NEAR`

`ARG Buffer:DWORD,`
`Start:WORD,NumSect:WORD,`
`Drive:BYTE= ArgLen        →          Inicializar búfer.`

`push bp                   →           Almacenar en pila.`

`mov bp,sp                 →          Almacenar valor bp.`

`push bx                   →          Permitir acceso a  los argumentos.`

`push cx                   →          Salvar registros.`

`push dx                   →          Salvar registros.`

`push ds                   →          Salvar registros.`

`mov al,Drive              →          Mover valor de Drive a al.`

`mov cx,NumSect            →          Mover valor de NumSect a cx.`

`mov dx,Start              →          Mover valor de Start a dx.`

`lds bx,Buffer             →          Preparar para lectura.`

`int 25h                   →          Ejecutar Interrupción 25h para lectura absoluta.`

`pop bx                    →          Quitar de la pila valor de bx.`

`pop ds                    →          Quitar de la pila valor de ds.`

`pop dx                    →          Recuperar registros.`

`pop cx                    →          Recuperar registros.`

`pop bx                    →          Recuperar registros`

`pop bp                    →          Recuperar registros.`

`ret ArgLen                →          Directiva de retorno.`

`_AbsoluteRead ENDP        →          Fin del procedimiento _AbsoluteRead`