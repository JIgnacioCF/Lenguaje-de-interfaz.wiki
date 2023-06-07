## Practica Pantalla
### Resumen
En esta práctica se muestra cómo se utilizan bloques de código que hacen que cuando se ejecute el programa en la terminal muestre el texto en algún color en especifico así como imprimirlo en algún lugar en especifico permitiéndonos imprimir texto a pantalla de la forma que nosotros creamos conveniente..

### Objetivo
Realizar impresiones de texto en la pantalla dando formato de color así como poner la posición en que se va a imprimir el texto.

### Introducción
Las macros son una herramienta útil para reducir la cantidad de código que se tiene que escribir y mejorar la legibilidad y mantenibilidad de los programas en lenguaje ensamblador. Además, las macros pueden aceptar parámetros, lo que les permite ser más flexibles y reutilizables en diferentes contextos.

### Metodología
![code-snapshot](https://github.com/JIgnacioCF/Lenguaje-de-interfaz/assets/111895507/49352fdc-688a-4202-8102-5f1e616e92e8)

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
![Screenshot from 2023-06-06 20-23-25](https://github.com/JIgnacioCF/Lenguaje-de-interfaz/assets/111895507/70592765-4de2-4d90-93ee-b99a3fc9c99b)

como resultado final obtenemos en pantalla el mensaje "Mensaje 1" puesto que en la línea 19 le estamos diciendo que va a imprimir lo que se encuentre cargado en `msg1` así como la longitud del mismo.

### Análisis
En esta ocasión, la macro nos sirve para no estar repitiendo la misma estructura de imprimir lo que está en nuestras variables, de esta manera solo se manda llamar a la etiqueta de nuestra macro junto con los dos parámetros que necesitemos para imprimir a pantalla.
Así mismo, la macro siempre debe cargarse antes de las secciones, por ello, es recomendable codificarlos fuera de la estructura de nuestro programa.

### Conclusiones
Creo que fue demasiado entendible cómo podemos utilizar una macro en su forma más sencilla. si bien podemos darle un uso más estructurado a una macro me queda claro que a diferencia de un procedimiento la macro puede ser de mayor utilidad cuando requerimos reducir el tamaño de nuestro código cuando se tiene un bloque de código más grande que se repite. 


