## 2.1 Ensamblador(y ligador) a utilizar.
Aunque todos los ensambladores realizan básicamente las mismas tareas, podemos clasificarlos de acuerdo a características.
Así podemos clasificarlos en:

### **Ensambladores Cruzados (Cross-Assembler).**
Se denominan así los ensambladores que se utilizan en una computadora que posee un procesador diferente al que tendrán las computadoras donde va a ejecutarse el programa objeto producido.

Ventajas: 
* permite aprovechar el soporte de mediosfísicos (discos, impresoras, pantallas, etc.)
* permite aprovechar el soporte de programación que ofrecen las máquinas potentes para desarrollar programas que luego van a ejecutar sistemas muy especializados en determinados tipos de tareas.

### **Ensambladores Residentes.**
Son aquellos que permanecen en la memoria principal de la computadora y cargan para su ejecución al programa objeto producido.
 
Ventajas: 
* se puede comprobar inmediatamente el programa sin necesidad de transportarlo de un lugar a otro y sin necesidad de programas simuladores.
* Es el indicado para desarrollos de pequeños sistemas de control y sencillos automatismo empleando microprocesadores.

Desventajas:
* Puede presentar problemas de espacio de memoria.
* Ocupará memoria el programa fuente y el programa objeto. Esto obliga a tener un espacio de memoria relativamente amplio.

## 2.2 Ciclos Numéricos.
![image](https://user-images.githubusercontent.com/111895507/222879131-810e68ae-388e-49d9-833f-2834b7fe0544.png)

Como en cualquier otro lenguaje de programación, hay ocasiones en las que es necesario hacer que el programa no siga una secuencia lineal, sino que repita varias veces una misma instrucción o bloque de instrucciones antes de continuar con el resto del programa, es para esto que se utilizan los ciclos.
Existen 5 tipos de ciclos predefinidos en ensamblador, aunque también se pueden crear ciclos personalizados, teniendo en cuenta los siguientes

1. LOOP: Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

2. LOOPE: Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

3. LOOPNE: Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loope.

4. LOOPZ: Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

5. LOOPNZ: Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loopz.

## 2.3 Captura básica de cadenas.
Dentro del lenguaje ensamblador no existe el tipo de dato cadena (String en otros lenguajes), por lo que para utilizarla es necesario tratar a las cadenas como un conjunto de caracteres reservados bajo el nombre de una sola variable.
El lenguaje ensamblador cuenta con instrucciones que por su naturaleza sirven para el manejo de cadenas, estas son:
* MOVSB: Mueve un byte desde una localidad de memoria hasta otra.
* MOVSW: Mueve una palabra desde una localidad de memoria hasta otra.
* LODSB: Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.
* LODSW: Carga en el registro acumulador (AX) el valor de la localidad de memoria determinada por DS:SI.

## 2.4 Comparación y Prueba
![image](https://user-images.githubusercontent.com/111895507/222908205-d700aec8-d035-4133-8fa7-958a68b8f9ca.png)

La instrucción CMP pro lo común es utilizada para comparar dos campos de datos, uno de los cuales están contenidos en un registro. El formato general para CMP es: 
`| [etiqueta:] | CMP | {registro/memoria}, {registro/memoria/inmediato} |`
Cuando se combinan con un prefijo REP y una longitud en el CX, de manera sucesiva CMPS puede comparar cadenas de cualquier longitud. Así mismo, CMPS proporciona una comparación alfanumérica, esto es, una comparación de acuerdo a con los valores ASCII. Algunas derivaciones de CMPS son las siguientes:
* `CMPSB` Compara bytes
* `CMPSD` Compara palabras dobles
* `CMPSW` Compara palabras

## 2.5 Saltos
La mayoría de los programas constan de varios ciclos en los que una serie de pasos se repite hasta alcanzar un requisito específico y varias pruebas para 
determinar qué acción se realiza de entre varias posibles.
Una instrucción usada comúnmente para la transferencia de control es la instrucción `JMP (jump, salto, bifurcación)`. Un salto es incondicional, ya que la operación transfiere el control bajo cualquier circunstancia. También JMP vacía el resultado de la instrucción previamente procesada; por lo que, un programa con muchas operaciones de salto puede perder velocidad de procesamiento.
 La distancia debe ser un salto corto, desde -128 hasta +127 bytes. Para una operación que exceda este límite, el ensamblador envía un mensaje como "salto relativo fuera de rango".

## 2.6 Ciclos Condicionales
![image](https://user-images.githubusercontent.com/111895507/222916571-df260c79-f62c-4832-99b2-ef38ba62362d.png)

 Los programas en lenguaje ensamblador utilizan instrucciones condicionales para implementar instrucciones de alto nivel, tales como las instrucciones IF y los ciclos. Cada una de las instrucciones condicionales implica una posible transferencia de control (salto) hacia una dirección de memoria distinta.

Así mismo, el programa se bifurca si se cumple cierta condición. Puede combinarse una amplia variedad de instrucciones de transferencia condicional para crear estructuras lógicas condicionales. La CPU interpreta las condiciones de verdadero/falso de acuerdo con el contenido de los registros CX y Flags. Por ejemplo: 
* mov al, 0: Asigna el valor cero al registro al.
* ciclo: Etiqueta a la que se hará referencia para el ciclo condicional.
* INC al: Aumenta en 1 el valor del registro al.
* CMP al, bl : Comparación entre el valor almacenado en al y el almacenado en bl.
* JL ciclo: Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta ciclo si el valor de al es menor al de bl.

##2.7 Incremento y Decremento.

![image](https://user-images.githubusercontent.com/111895507/222916195-c1766516-c1cd-419b-bd96-b887dadec981.png)

Son las instrucciones más básicas a la hora de hacer operaciones con registros: 
* `INC` incrementa el valor de un registro, o de cualquier posición en memoria en una unidad. 
* `DEC` decrementa el valor de un registro, o de cualquier posición en memoria en una unidad.
Por ejemplo:
* `Instrucción INC` INC AX -> Incrementa en uno el valor de AX
* `Instrucción DEC` DEC AX -> Decremento AX, le resta uno.

## 2.8 Captura de cadenas con formato.
El capturar cadenas con formato permite el movimiento, comparación o búsqueda rápida entre bloques de datos, las instrucciones son las siguientes:
* `MOVC`: Esta instrucción permite transferir un carácter de una cadena.
* `MOVW`: Esta instrucción permite transferir una palabra de una cadena.
* `CMPC`: Este comando es utilizado para comparar un carácter de una cadena.
* `CMPW`: Esta instrucción es utilizada para comparar una palabra de una cadena.
* `SCAC`: Esta instrucción permite buscar un carácter de una cadena.
* `SCAW`: Esta instrucción se utiliza para buscar una palabra de una cadena.
* `LODC`: Esta instrucción permite cargar un carácter de una cadena.
* `LODW`: Esta instrucción es utilizada para cargar una palabra de una cadena.
* `STOC`: Esta instrucción permite guardar un carácter de una cadena.
* `STOW`: Esta instrucción es utilizada para guardar  una palabra de una cadena.

## 2.9 Instrucciones Aritméticas.
![image](https://user-images.githubusercontent.com/111895507/222923538-fa83772c-b990-4baa-9dc5-f3e89a43742e.png)

* `ADC` **Adición con acarreo** Lleva a cabo la suma de dos operandos y suma uno al resultado en caso de que la bandera CF esté activada, esto es, en caso de que exista acarreo. El resultado se guarda en el operando destino.
* `ADD` **Adición de los operandos** Suma los dos operandos y guarda el resultado en el operando destino.
* `DIV` **División sin signo** El divisor puede ser un byte o palabra y es el operando que se le da a la instrucción. Si el divisor es de 8 bits se toma como dividendo el registro de 16 bits AX y si el divisor es de 16 bits se tomara como dividendo el registro par DX:AX, tomando como palabra alta DX y como baja AX. Si el divisor fue un byte el cociente se almacena en el registro AL y el residuo en AH, sí fue una palabra el cociente se guarda en AX y el residuo en DX.
* `IDIV` **División con signo** Consiste básicamente en lo mismo que la instrucción DIV, solo que esta última realiza la operación con signo.
* `MUL` **Multiplicación sin signo** El ensamblador asume que el multiplicando será del mismo tamaño que el del multiplicador, por lo tanto multiplica el valor almacenado en el registro que se le da como operando por el que se encuentre contenido en AH si el multiplicador es de 8 bits o por AX si el multiplicador es de 16 bits.
* `IMUL` **Multiplicación de dos enteros con signo** Este comando hace lo mismo que el anterior, solo que si toma en cuenta los signos de las cantidades que se multiplican. Los resultados se guardan en los mismos registros que en la instrucción MUL.
* `SBB` **Substracción con acarreo** Esta instrucción resta los operandos y resta uno al resultado si CF está activada. El operando fuente siempre se resta del destino. Este tipo de substracción se utiliza cuando se trabaja con cantidades de 32 bits.
* `SUB` **Substracción** Resta el operando fuente del destino.

## 2.10 Manipulación de la pila.
![image](https://user-images.githubusercontent.com/111895507/222923887-035091e1-3584-45a7-9022-475cca215015.png)

La pila es un grupo de localidades de memoria que se reservan para contar con un espacio de almacenamiento temporal cuando el programa se está ejecutando. La pila es una estructura de datos del tipo LIFO (Last In First Out), esto quiere decir que el último dato que es introducido en ella, es el primero que saldrá al sacar datos de la pila.
Para la manipulación de la pila ensamblador cuenta con dos instrucciones específicas, las cuales son las siguientes:

### Push
Esta instrucción permite almacenar el contenido del operando dentro de la última posición de la pila, por ejemplo: 
`Push ax` -> El valor contenido en ax es almacenado en el último espacio de la pila.

### Pop
Esta instrucción toma el último dato almacenado en la pila y lo carga al operando, por ejemplo:
`Pop bx` -> El valor contenido en el último espacio de la pila se almacena en el registro.

## 2.11 Obtención de cadena con representación decimal.
![image](https://user-images.githubusercontent.com/111895507/225833815-2be45805-9142-4862-a075-987e92a021c7.png)

En las computadoras el formato natural para la aritmética es el binario. La representación del número decimal 1; 527 en los tres formatos decimales:
* ASCII 31 35 32 37 (cuatro bytes)
* BCD desempaquetado 01 05 02 07 (cuatro bytes)
* BCD empaquetado 15 27 (dos bytes)
El procesador realiza aritmética en valores ASCII y BCD un dígito a la vez. Ya que los datos son ingresados desde un teclado signican que están en formato ASCII, la representación en memoria de un número decimal ingresado tal como 1234 es 31323334H. Pero realizar aritmetica sobre tal número implica un tratamiento especial. Las instrucciones AAA y AAS realizan aritmética de manera directa sobre números ASCCI

## 2.12 Instrucciones Lógicas.
![image](https://user-images.githubusercontent.com/111895507/225825909-0ba8d2f2-cbf0-4a5a-8c5f-afb0e87c0cb5.png)

Ensamblador cuenta con un grupo de cuatro instrucciones lógicas a nivel de bit, las cuales con excepción de la primera requieren de dos operandos, estas son las siguientes:
* NOT: La instrucción NOT o negación requiere un solo operando y su función es cambiar el estado de los bits del mismo, es decir, cambiar los ceros por unos y los unos por ceros.
* AND: Esta instrucción también conocida como producto lógico requiere de dos operandos y su valor será igual a uno cuando los bits que se comparen ambos sean uno.
* OR: La instrucción OR también conocida como suma lógica requiere de dos operandos y su valor será uno si alguno de los bits que compara es uno.
* XOR: La instrucción XOR o suma lógica exclusiva requiere dos operandos, los cuales se comparan y el resultado obtenido es uno cuando uno de los bits es uno y el otro cero.

## 2.13 Desplazamiento y rotación.
![image](https://user-images.githubusercontent.com/111895507/225832341-81feb7f9-f032-4c15-a785-b0746c0aa72f.png)

Las instrucciones de desplazamiento son cuatro: `shl` `shr` `sar` y `sal`; y su objetivo es desplazar los bits de un operando un determinado número de posiciones a la izquierda o a la derecha. 

Las instrucciones de rotación, que son parte de la capacidad lógica de la computadora, pueden realizar las siguientes acciones:
1. Hacer referencia a un byte o a una palabra.
2. Hacer referencia a un registro o a memoria.
3. Realizar rotación a la derecha o a la izquierda. El bit que es desplazado fuera llena el espacio vacante en la memoria o registro y también se copia en la bandera de acarreo.
4. Realizar rotación hasta 8 bits en un byte, 16 bits en una palabra y 32 bits en una palabra doble.
5. Realizar rotación lógica (sin signo) o aritmética (con signo).




## 2.14 Obtención de una cadena con la representación hexadecimal.
![image](https://user-images.githubusercontent.com/111895507/225827375-742e45fe-3580-401a-bc86-a5958d73f444.png)

Obtención de una cadena con la representación hexadecimal La conversión entre numeración binaria y hexadecimal es sencilla. Lo primero que se hace para una conversión de un número binario a hexadecimal es dividirlo en grupos de 4 bits, empezando de derecha a izquierda. En caso de que el último grupo (el que quede más a la izquierda) sea menor de 4 bits se rellenan los faltantes con ceros. 

## 2.15 Captura y almacenamiento de datos numéricos.
![image](https://user-images.githubusercontent.com/111895507/225828207-974ea306-e856-4b0a-8504-1dd9d40fb480.png)

Las variables numéricas son muy útiles en ensamblador de la misma forma que en otros lenguajes de programación, ya que permiten al programador hacer operaciones aritméticas con datos que se desconocen al momento de la compilación.

La utilización de datos numéricos es similar a la de cadenas, con la diferencia de que en vez de declarar las variables como db, se declaran como dw, lo cual significa que son variables numéricas.

## 2.16 Operaciones básicas sobre archivos de disco.
![image](https://user-images.githubusercontent.com/111895507/225829734-0ddaec88-e71a-4b01-86f8-f224e071d243.png)

Hay dos formas diferentes de utilizar archivos en ensamblador, la primera y más antigua es mediante bloques de control de archivo o FCB por sus siglas en inglés y la segunda es mediante handles o canales de comunicación.

`FCB` (File Control Block): Permite tener un gran número de archivos abiertos  y crear volúmenes en dispositivos de almacenamiento. Por ejemplo:

*` mov ah, 0FH` Servicio para abrir un archivo.

* `mov dx, OFFSET Archivo` Se carga la dirección del archivo a dx, ‘Archivo’ es una variable que contiene la dirección del archivo al que se desea acceder.

* `Int 21h ` Se llama la interrupción 21h, la cual ejecutara el servicio 0FH.

`Handles`: Permite un manejo de errores más simple, utiliza la estructura de directorio del sistema operativo y es más sencillo para el programador. por ejemplo:
* `3CH` Crea un nuevo archivo.

* `40H` Escribe sobre un archivo existente.

* `3EH` Cierra un archivo que se encuentre abierto.




## Bibliografía.
* De Claudiomanzanero, V. T. L. E. (2017, 10 noviembre). Unidad 2: Programación Básica 2.1.- Ensamblador (y ligador) a utilizar. WordPress.com. https://lenguajesdeinterfaz.wordpress.com/2017/11/10/unidad-2-programacion-basica-2-1-ensamblador-y-ligador-a-utilizar/
* 2.3 Ciclos numéricos. (2018, 12 noviembre). Lenguajes de interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-3-ciclos-numericos/
* L. (2020, 17 marzo). 2.3 Captura básica de cadenas. https://leonelalfaroalfaro18.blogspot.com/2020/03/23-captura-basica-de-cadenas.html
* Instituto Tecnológico de Piedras Negras. (2013, 9 diciembre). Unidad II: Programación básica. itpn.mx. http://itpn.mx/recursosisc/6semestre/lenguajesdeinterfaz/Unidad%20II.pdf
* 2.7 Ciclos condicionales. (2018, 12 noviembre). Lenguajes de interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-7-ciclos-condicionales/
* Pereira, Y. (2020, 17 marzo). 2.8 Captura de cadenas con formato. https://yulizetpereira.blogspot.com/2020/03/28-captura-de-cadenas-con-formato.html
* D. (2020a, mayo 1). 2.10 Manipulación de la pila. https://lenguajesdeinterfazimdd.blogspot.com/2020/04/210-manipulacion-de-la-pila.html
* 2.13 Instrucciones lógicas. (2018, 12 noviembre). Lenguajes de interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-13-instrucciones-logicas/
* 2.15 Obtención de una cadena con la representación hexadecimal. (2018, 12 noviembre). Lenguajes de interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-15-obtencion-de-una-cadena-con-la-representacion-hexadecimal/
* 2.16 Captura y almacenamiento de datos numéricos. (2018, 12 noviembre). Lenguajes de interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-16-captura-y-almacenamiento-de-datos-numericos/
* 2.17 Operaciones básicas sobre archivos. (2018, 12 noviembre). Lenguajes de interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-17-operaciones-basicas-sobre-archivos/
* De Claudiomanzanero, V. T. L. E. (2017b, noviembre 27). 2.13 DESPLAZAMIENTO Y ROTACIÓN. WordPress.com. https://lenguajesdeinterfaz.wordpress.com/2017/11/27/2-13-desplazamiento-y-rotacion/
* Gutiérrez, G. V. (s. f.). UNIDAD 2. prezi.com. https://prezi.com/y5nr_na4vfjr/unidad-2/?frame=6acbc479aefa224df4510ebfd12e154e13c7d295












