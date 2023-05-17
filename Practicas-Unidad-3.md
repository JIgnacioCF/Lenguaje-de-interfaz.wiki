## Practica IF
### Resumen
En esta práctica se muestra cómo se realiza la comparación de un numero con otro, si el numero cumple con la condición de nuestro if, entonces cambiara el valor a un nuevo número.
### Objetivo
Aprender a realizar una expresión condicional IF en ensamblador.

### Introducción
Un if en programación se utiliza para evaluar una expresión condicional: si se cumple la condición (es verdadera), ejecutará un bloque de código. Si es falsa, es posible ejecutar otras sentencias.

### Metodología
![if](https://user-images.githubusercontent.com/111895507/233765019-a010882e-5b70-43f8-9adb-70fc2d4fb3b5.png)

* en la línea 2 declaramos una variable resultado que se llamara `resb` para la cual se reservara 1 byte.
* en la línea 5 declaramos nuestra variable global `global _start`.
* en la línea 9 se le asigna a `eax` un valor de 8.
* en la línea 10 se le asigna a `ebx` el valor de 9 el cual puede cambiar si se cumple nuestra condición.
* en la línea 12 se compara si el registro es igual a 5.
* en la línea 13 se hace un salto condicional si es 0 con la etiqueta `funcionif`.
* en la línea 14 se hace un salto incondicional llamado `salir`  el cual saltara a donde se mande llamar independientemente de la comparación.
* en la línea 16 en caso de que cumpla con la condición de la línea 13, cambiara el valor de `ebx` de 9 a 1.
* en la línea 19 se ubica nuestra etiqueta `salir` la cual entrara en función si no se cumple con lo establecido en la línea 13.
* en la línea 21 se convierte a código ascii.
* en la línea 22 se guardara el resultado en nuestra variable resultado.
* de la línea 24 a la 28 se manda llamar al sistema para que imprima en pantalla los resultados
* de la línea 30 a la 32 se manda llamar la interrupción al sistema para que finalice.
  

### Resultados
![Screenshot from 2023-04-17 13-00-18](https://user-images.githubusercontent.com/111895507/233765790-b2b036a7-1134-4847-817c-1f589f16770b.png)

como resultado final obtenemos en pantalla un 9 ya que se comparó el 8 que asignamos a `eax` con nuestra etiqueta `cmp` la cual hará la comparación con un 5 y al no ser iguales, salta a la etiqueta salir y muestra el 9 en pantalla.

### Análisis
se cumplió satisfactoriamente con el objetivo de la práctica, cabe señalar que también se hizo la prueba cuando `eax` se le asigno un valor de 5 cumpliendo así con la comparación y al ser iguales  cuando se compila el programa muestra en pantalla un 1.

### Conclusiones
Creo que fue demasiado entendible cómo funciona un if en ensamblador y cómo podemos hacer uso de los saltos condicionales e incondicionales para que cumpla con ciertas condiciones y así mismo con el uso y aplicación adecuado de las etiquetas el programa pueda compilar exitosamente el código.

## Practica FOR
### Resumen
En esta práctica se muestra cómo funciona un ciclo for en ensamblador en donde se hará uso de la función `loop` y así mismo se le indicara donde es que debe de terminar el ciclo para que se guarde en un contador y este se muestre a pantalla.

### Objetivo
Aprender a realizar una expresión condicional FOR en ensamblador.

### Introducción
La instrucción `for` permite repetir una instrucción o una instrucción compuesta un número especificado de veces. El cuerpo de una instrucción for se ejecuta cero o más veces hasta que una condición opcional sea false

### Metodología
![for](https://user-images.githubusercontent.com/111895507/233768052-0cf5a5b5-7d1e-48bf-967a-308364975b96.png)

* en la línea 2 declaramos una variable resultado que se llamara `resb` para la cual se reservara 1 byte.
* en la línea 5 declaramos nuestra variable global `global _start`.
* en la linea 8 a `ecx` le asignamos un valor de 3 que es la cantidad de veces que nuestro ciclo se repetirá.
* en la linea 9 `eax` se podria considerar como nuestro contador el cual recibirá el nuevo valor cada que el ciclo de una vuelta.
* en la línea 12 le decimos con la funcion `add` que va a sumarle a `eax` los valores que tenga `ecx`.
* en la linea 13 declaramos nuestra funcion `loop for` el cual se repetira las veces que le indiquemos en la linea 8.
* en la linea 15 una vez terminado el ciclo, le decimos que el resultado de la suma que esta almacenado en `eax` lo convierta a codigo ascii.
* en la línea 16 se guardara el resultado en nuestra variable resultado.
* de la línea 18 a la 22 se manda llamar al sistema para que imprima en pantalla los resultados
* de la línea 24 a la 26 se manda llamar la interrupción al sistema para que finalice.
  

### Resultados
![Screenshot from 2023-04-19 11-30-22](https://user-images.githubusercontent.com/111895507/233769640-ce3b4be4-6c0f-4a14-aa3f-f2b72d8daa11.png)

como resultado final obtenemos en pantalla un 6 ya que la primer vuelta que da nuestro ciclo almacena en nuestro contador `eax` un 1, la segunda vuelta ahora es un 2 más un 1 que ya teníamos,  `eax` ahora hará la suma y tendrá el valor de 3, la 3er y última vuelta es un 3 más un 3 que tenemos en el contador el siguiente y ultimo valor que tomara nuestro contador `eax` será un 6 que es el que muestra en pantalla cuando se compila el código.

### Análisis
se cumplió satisfactoriamente con el objetivo de la práctica, cabe señalar que el FOR utiliza el registro `ecx` en 1 cada que se ejecuta la función
`loop` y compara cuando el registro `ecx` llega a cero se brincar la siguiente función.

### Conclusiones
Esta práctica aunque fue un ejemplo sencillo si está en lo personal un poco confusa ya que debo de tener bien en claro en que me puede servir y si es que me va a servir para algo que quiera desarrollar. ahorita por ser un caso sencillo es entendible en su mayoría pero si aumentamos la complejidad puede que se me dificulte entenderlo.

## Practica Procedimiento
### Resumen
En esta práctica se muestra cómo se utiliza un procedimiento y como es que se manda llamar dependiendo de la tarea que se esté realizando.

### Objetivo
Aprender a utilizar un procedimiento en ensamblador.

### Introducción
En ensamblador, un procedimiento es un conjunto de instrucciones que realizan una tarea específica y que se puede llamar desde diferentes partes del programa . Los procedimientos son comúnmente utilizados para evitar la repetición de código y mejorar la modularidad del programa.

### Metodología
![procedimiento](https://github.com/JIgnacioCF/Lenguaje-de-interfaz/assets/111895507/fc9c1282-2a7a-4831-822c-c0e6a8e02b5e)

* De la línea 2 a la 5 estamos declarando los mensajes que vamos a utilizar para mostrar en pantalla tal cual lo hemos hecho anteriores veces. 
* En la línea 8 declaramos nuestro procedimiento con la etiqueta `imprime`.
* En las línea 9 y 10 mandamos imprimir a pantalla.
* En la línea 11 mandamos la interrupción al sistema.
* En la línea 12 la función `ret` nos permite regresar a la línea donde se llame el procedimiento.
* En la línea 14 declaramos nuestra variable global.
* En la línea 17 cargamos nuestro mensaje.
* En la línea 18 cargamos el valor de su longitud.
* En la línea 19 mandamos llamar nuestro procedimiento imprime el cual se brinca hasta el procedimiento, ejecuta el cuerpo del procedimiento y se regresa a la línea después de donde se manda llamar al registro.
* De la línea 20 a la 22 se manda llamar la interrupción al sistema para finalizar.
  

### Resultados
![Screenshot from 2023-05-17 06-36-44](https://github.com/JIgnacioCF/Lenguaje-de-interfaz/assets/111895507/9118a68a-4b6f-4ba5-a151-6d2ec3d779fe)

como resultado final obtenemos en pantalla el mensaje "Mensaje 1" que se está mando llamar en la línea 19 con la etiqueta `call imprime`

### Análisis
Siempre que se termine el cuerpo del procedimiento se debe de llamar a la función `ret` que nos permite regresar a la línea donde fue llamado el procedimiento ya que si no lo mandamos llamar este nos marcara error.

### Conclusiones
Creo que fue demasiado entendible cómo funciona un procedimiento en ensamblador, así mismo me queda claro que podemos hacer más simple nuestro código utilizando un procedimiento así nos evitamos de estar repitiendo líneas de código y en su lugar mandar llamar nuestro procedimiento.


## Practica Macro
### Resumen
En esta práctica se muestra cómo se utiliza una macro y como es que se manda a llamar dentro del sistema para facilitar y reducir el código en nuestro programa.

### Objetivo
Aprender a utilizar una macro en ensamblador.

### Introducción
Las macros son una herramienta útil para reducir la cantidad de código que se tiene que escribir y mejorar la legibilidad y mantenibilidad de los programas en lenguaje ensamblador. Además, las macros pueden aceptar parámetros, lo que les permite ser más flexibles y reutilizables en diferentes contextos.

### Metodología
![macro](https://github.com/JIgnacioCF/Lenguaje-de-interfaz/assets/111895507/bb7d9b3e-aeff-40aa-90cf-0679f883b482)

* En la línea 1 cargamos nuestra macro con el nombre `imprime`
* En las líneas 2 y 3 cargamos los mensajes para imprimir a pantalla. 
* En las líneas 4 y 5 se carga el número del parámetro que se va a utilizar.
* En la línea 6 mandamos llamar la interrupción del sistema para imprimir, esto dentro del cuerpo de la macro.
* En la línea 7 utilizamos el `endmacro` para decirle al programa que se ha terminado el cuerpo de nuestra macro.
* Dentro de nuestra `section .data` de la línea 10 a la 13 declaramos los mensajes que se van a mostrar en pantalla así como la longitud de cada uno de los mensajes.
* Dentro de nuestra `section .text` declaramos nuestra variable global.
* En la línea 19 mandamos llamar a nuestra macro con el nombre que le dimos, en este caso "imprime" junto con los dos parámetros que ocupamos que en este caso será lo que este cargado en `msg1` así como su longitud.
* para finalizar el programa de la línea 21 a la 23 mandamos la interrupción final al sistema.

### Resultados
![Screenshot from 2023-05-17 06-36-04](https://github.com/JIgnacioCF/Lenguaje-de-interfaz/assets/111895507/3935d1a4-e9fa-41c3-9132-2d2549604a6a)

como resultado final obtenemos en pantalla el mensaje "Mensaje 1" puesto que en la línea 19 le estamos diciendo que va a imprimir lo que se encuentre cargado en `msg1` así como la longitud del mismo.

### Análisis
En esta ocasión, la macro nos sirve para no estar repitiendo la misma estructura de imprimir lo que está en nuestras variables, de esta manera solo se manda llamar a la etiqueta de nuestra macro junto con los dos parámetros que necesitemos para imprimir a pantalla.
Así mismo, la macro siempre debe cargarse antes de las secciones, por ello, es recomendable codificarlos fuera de la estructura de nuestro programa.

### Conclusiones
Creo que fue demasiado entendible cómo podemos utilizar una macro en su forma más sencilla. si bien podemos darle un uso más estructurado a una macro me queda claro que a diferencia de un procedimiento la macro puede ser de mayor utilidad cuando requerimos reducir el tamaño de nuestro código cuando se tiene un bloque de código más grande que se repite. 