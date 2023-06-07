## Practica Pantalla
### Resumen
En esta práctica se muestra cómo se utilizan bloques de código que hacen que cuando se ejecute el programa en la terminal muestre el texto en algún color en especifico así como imprimirlo en algún lugar en especifico permitiéndonos imprimir texto a pantalla de la forma que nosotros creamos conveniente..

### Objetivo
Realizar impresiones de texto en la pantalla dando formato de color así como poner la posición en que se va a imprimir el texto.

### Introducción
En resumen, dar formato personalizado en ensamblador para imprimir en pantalla puede hacer que lo que se imprime apantalla tenga una funcionalidad especifica dentro de la ejecución del programa o para lograr que tenga algún aspecto en especifico.

### Metodología
![code-snapshot](https://github.com/JIgnacioCF/Lenguaje-de-interfaz/assets/111895507/49352fdc-688a-4202-8102-5f1e616e92e8)

* En la línea 1 cargamos nuestra macro con el nombre `imprime` junto con la cantidad de parámetros que se van a necesitar.
* En las líneas 2 y 3 cargamos los mensajes para imprimir a pantalla. 
* En las líneas 4 y 5 se carga el número del parámetro que se va a utilizar.
* En la línea 6 mandamos llamar la interrupción del sistema para imprimir, esto dentro del cuerpo de la macro.
* En la línea 7 utilizamos el `endmacro` para decirle al programa que se ha terminado el cuerpo de nuestra macro.
* Dentro de nuestra `section .data` en la línea 10 declaramos el texto a imprimir y en la 11 determinamos la longitud del mensaje.
* En la linea 13 se declara  la variable `código` para el formato que se le va a dar al texto que se imprimirá en pantalla como el color de texto y la posición en que se mostrara en pantalla.
* En la línea 14 se carga la longitud del mensaje que se guardo en `codigo`
* En la línea 19 se declara nuestra `section .text` para declara nuestra variable global que se encuentra en la línea 20.
* De la línea 24 a la 27 se manda a imprimir a pantalla.
* De la línea 29 a la 31 se menada llamar la interrupción al sistema para terminar el programa.

### Resultados
![Screenshot from 2023-06-06 20-23-25](https://github.com/JIgnacioCF/Lenguaje-de-interfaz/assets/111895507/70592765-4de2-4d90-93ee-b99a3fc9c99b)

como resultado final obtenemos en pantalla el mensaje "-------texto-------" el cual empieza a imprimirse desde la posición 20 sin embargo en la versión que yo manejo no muestra los colores que se le fueron aplicados. 

### Análisis
En la línea 13 se encuentran los códigos para decirle a la pantalla que colores va a imprimir a pantalla, estos deben de ir siempre con un código de escape para después mandarle un color en especifico a la pantalla se le debe poner un numero del 1 al 7 y cada numero representa un color. el "40" nos dice que el 4 indica que modificaremos el fondo y el 0 que va a ser de color negro. "2j" sirve para eliminar todo el texto que ya hemos escrito y el "5;20f" nos dice que dará 5 saltos y se posicionara en la columna 20.

### Conclusiones
Creo que esta practica cumple con su función de enseñarnos como podemos darle formato al textos que se muestran dentro de la terminal cuando se imprime a pantalla, cabe mencionar que se debe saber como funcionan estos bloques de código para saber que estamos haciendo de otra forma nos obtendremos el resultado deseado.


