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