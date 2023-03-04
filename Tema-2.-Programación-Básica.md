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

### 1. LOOP: 
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

### 2. LOOPE: 
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

### 3. LOOPNE: 
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loope.

### 4. LOOPZ: 
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

### 5. LOOPNZ: 
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loopz.

## 2.3 Captura basica de cadenas.
Dentro del lenguaje ensamblador no existe el tipo de dato cadena (string en otros lenguajes), por lo que para utilizarla es necesario tratar a las cadenas como un conjunto de caracteres reservados bajo el nombre de una sola variable.
El lenguaje ensamblador cuenta con instrucciones que por su naturaleza sirven para el manejo de cadenas, estas son:
* MOVSB: Mueve un byte desde una localidad de memoria hasta otra.
* MOVSW: Mueve una palabra desde una localidad de memoria hasta otra.
* LODSB: Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.
* LODSW: Carga en el registro acumulador (AX) el valor de la localidad de memoria determinada por DS:SI.



