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
Para la manipulación de la pila ensamblador cuenta con dos instrucciones especificas, las cuales son las siguientes:

### Push
Esta instrucción permite almacenar el contenido del operando dentro de la última posición de la pila, por ejemplo: 
`Push ax` -> El valor contenido en ax es almacenado en el último espacio de la pila.

### Pop
Esta instrucción toma el último dato almacenado en la pila y lo carga al operando, por ejemplo:
`Pop bx` -> El valor contenido en el último espacio de la pila se almacena en el registro.

## Bibliografía.
* De Claudiomanzanero, V. T. L. E. (2017, 10 noviembre). Unidad 2: Programación Básica 2.1.- Ensamblador (y ligador) a utilizar. WordPress.com. https://lenguajesdeinterfaz.wordpress.com/2017/11/10/unidad-2-programacion-basica-2-1-ensamblador-y-ligador-a-utilizar/
* 2.3 Ciclos numéricos. (2018, 12 noviembre). Lenguajes de interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-3-ciclos-numericos/
* L. (2020, 17 marzo). 2.3 Captura básica de cadenas. https://leonelalfaroalfaro18.blogspot.com/2020/03/23-captura-basica-de-cadenas.html
* Instituto Tecnológico de Piedras Negras. (2013, 9 diciembre). Unidad II: Programación básica. itpn.mx. http://itpn.mx/recursosisc/6semestre/lenguajesdeinterfaz/Unidad%20II.pdf
* 2.7 Ciclos condicionales. (2018, 12 noviembre). Lenguajes de interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-7-ciclos-condicionales/
* Pereira, Y. (2020, 17 marzo). 2.8 Captura de cadenas con formato. https://yulizetpereira.blogspot.com/2020/03/28-captura-de-cadenas-con-formato.html
* D. (2020a, mayo 1). 2.10 Manipulación de la pila. https://lenguajesdeinterfazimdd.blogspot.com/2020/04/210-manipulacion-de-la-pila.html











