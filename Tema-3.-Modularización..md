# Modularización
La modularización en ensamblador es un proceso que consta de dividir el bloque de código en pequeños segmentos que permuta al desarrollador poder compilar le código de una manera más optima. cada segmento del código se puede compilar por separado dando posibilidad a los desarrolladores a detectar y corregir errores en el código a ensamblar lo cual simplifica de gran manera la forma en que se puede compilar nuestro código.

## 3.1. Procedimientos.

![image](https://user-images.githubusercontent.com/111895507/236002589-95e4011c-0a71-49d2-ac0f-0cdcca536cf6.png)

Un procedimiento es una colección de instrucciones relacionadas que cumplen con una tarea especifica. Asi mismo, contienen instrucciones que podemos ejecutar en diferentes partes.

Dependiendo de su extensión y complejidad, un programa puede contener uno, algunos o inclusive cientos de procedimientos. Para emplear un procedimiento en un programa se requiere definir el procedimiento y llamarlo. Al definir a un procedimiento escribimos las instrucciones que contiene. Al llamar al procedimiento transferimos el control del flujo del programa al procedimiento para que sus instrucciones se ejecuten.

### Sintaxis
La sintaxis de la definición de un procedimiento es la siguiente:

* _ **proc** nomProc_
* _proposición_
* _[proposición]_
* _..._
* _**endp** [**nomProc**]_

Las etiquetas `proc` y `endp` marcan el inicio y el final del procedimiento y no generan código. `nomProc` es el nombre del procedimiento y etiqueta la primera instrucción del procedimiento.

### Llamada a un procedimiento
La llamada a un procedimiento normalmente tiene la siguiente forma:
** call nomProc**
La instrucción `call` Llama a un procedimiento, Sintaxis: `call etiqueta`. `nomProc` es el nombre que se le dio al procedimiento al definirlo.
### ret
Regresa de un procedimiento, Sintaxis: `ret`
Si el procedimiento del que se va a regresar se encuentra en el mismo segmento en el que se encuentra su llamada, la instrucción **ret** extrae de la pila el desplazamiento de la siguiente instrucción después de la llamada al procedimiento, el cual fue insertado en la pila por la llamada al procedimiento y lo carga en el registro apuntador.

## 3.2 Macros
![image](https://user-images.githubusercontent.com/111895507/236008593-eff11392-42df-497b-98e9-0b6ea9d50688.png)

Una macro es un símbolo definido por el usuario el cual contiene un conjunto de instrucciones para, una vez que se tenga definida, podamos utilizarla en nuestro programa. Cada vez que se llama una macro en un programa, el ensamblador, en lugar de la llamada a la macro, copia y pega el código real de la misma.

Si se define una macro sin parámetros de entrada se le llama simplemente con su nombre, como si fuera una nueva instrucción de ensamblador. Cuando una macro recibe parámetros, éstos se le pasan al momento de llamarla separados por coma. Se utilizan las directivas `MACRO`, `ENDM` y `LOCAL`. La estructura para definir una macro es la siguiente:

* Nombre Macro **MACRO** parámetro_1, parámetro_2,… 
* **LOCAL** Etiqueta_interna_1, Etiqueta_Interna_2,…
* *** Conjunto de instrucciones de la función *** 
* **ENDM**

### Ventajas y Desventajas
Ventajas:
* Menor posibilidad de cometer errores por repetición.
* Mayor flexibilidad en la programación al permitir el uso de parámetros.
* Código fuente más compacto.
* Al ser más pequeño el código fuente, también es más fácil de leer por otros.

Desventajas:
* El código ejecutable se vuelve más grande con cada llamada a la macro.
* Las macros deben ser bien planeadas para evitar la redundancia de código.

