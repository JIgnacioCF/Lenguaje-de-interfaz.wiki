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
En esta práctica se muestra cómo funciona un ciclo for en ensamblador en donde se hara uso de la funcion `loop` y asi mismo se le indicara donde es que debe de terminar el ciclo para que se guarde en un contador y este se muestre a pantalla.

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