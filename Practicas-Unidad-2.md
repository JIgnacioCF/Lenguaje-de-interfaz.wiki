## Practica InputUser
### Resumen
En esta practica se muestra como el usuario ingresa datos al sistema y son mostrados a pantalla.

### Objetivo
configurar nuestro sistema operativo para poder conocer y trabajar con ensamblador.

### Introducción
El motivo de esta práctica es comprender como el usuario puede ingresar datos en el sistema y que estos mismo sean mostrados en pantalla cuando el usuario así lo requiera.

### Metodología
![Screenshot from 2023-03-17 12-40-50](https://user-images.githubusercontent.com/111895507/226077331-1730e830-bfe9-4904-87ad-9e5429b4328d.png)
![Screenshot from 2023-03-17 12-41-10](https://user-images.githubusercontent.com/111895507/226077335-12093baa-aba8-4028-9c52-916bb9885cc3.png)
![Screenshot from 2023-03-17 12-41-21](https://user-images.githubusercontent.com/111895507/226077313-a99ed8fb-50f6-4a48-a8ec-c37160acfa00.png)

* En la línea 32 sirve para especificar el largo del mensaje y sirve mucho para no tener problemas con la extensión del arreglo, de igual forma sirve para automatizar esa parte y no tener que pedirlo a cada rato.  
* el numero 10 en la línea 2 sirve como salto de línea.
* en la línea 24 se guarda lo que el usuario registra.
* eax4 y eb1 sirven para imprimir.
* mov eax3  para recibir datos de la terminal para guardarla en la variable "numero" donde solo se aguardan números de 2 dígitos y después se imprime el mensaje 2 ya que hace lo mismo que el mensaje 1.
* si le ponemos un numero 3 en mov edx en la línea 27 podría imprimir números de 0 a 999.
* el mensaje 3 es un salto de línea y ahí termina el programa.

### Resultados
![Screenshot from 2023-03-17 13-38-52](https://user-images.githubusercontent.com/111895507/226077914-1e3deaa8-4e50-4cf4-9f7f-196290441194.png)

Como resultado final obtuvimos el mandar a pantalla un mensaje pidiendo ingresar un número, posteriormente se  muestra el mensaje con el número que el usuario ingreso.

### Análisis
Analizando el funcionamiento de esta práctica puedo ver que ensamblador puede ser también interactivo en los casos que así se requiera y creo que nos servirá más adelante.

### Conclusiones
me queda claro cómo se puede mandar a llamar las cadenas que uno programa en el sistema así como la forma de mandar llamar una variable donde se guarda un mensaje para que sea más fácil y más rápido su llamada a pantalla.

## Practica Jump
### Resumen
En esta práctica se muestra cómo funciona el salto en ensamblador.

### Objetivo
Conocer como es estructurado un salto a donde nosotros lo necesitemos.

### Introducción
los saltos en ensamblador al igual que en otros programas cumplen una función específica que es hacer que el sistema brinque cierta parte del código cuando es programado dentro del sistema.

### Metodología
![Screenshot from 2023-03-17 12-39-08](https://user-images.githubusercontent.com/111895507/226079478-86ec87c0-5f2e-4930-b1ce-0e7c1e26601d.png)
![Screenshot from 2023-03-17 12-39-22](https://user-images.githubusercontent.com/111895507/226079497-97215d0a-a244-4b0e-8b83-a249b33f4091.png)

* en la línea 3 el símbolo $ se utiliza porque es nativo de ensamblador y este determina donde se encuentra el mensaje dentro del arreglo.
* en la linea 14 se establece la etiqueta `jmp` que junto con la `etiqueta2` nos dice que una vez que el programa este leyendo linea a linea se va a saltar directamente a la `etiqueta2` sin tomar en cuenta  lo que haya en la `etiqueta1`.
* una vez que salta a la `etiqueta2` manda llamar el mensaje que contiene el mensaje2 y hace una llamada al sistema para mostrarlo a pantalla.
* en las lineas 32 a la 34 le dice al sistema que termine el programa.

### Resultados
![Screenshot from 2023-03-17 13-40-15](https://user-images.githubusercontent.com/111895507/226080494-6a006cc3-05ce-433f-9904-188ee2797bf4.png)

Como resultado final obtuvimos que el sistema brinque inmediatamente a la `etiqueta2` y que muestre el mensaje que se le asigno al `mensaje2` que era "Etiqueta 2"

### Análisis
Analizando el funcionamiento de esta práctica puedo ver que los saltos deben utilizarse lógicamente para que cumplan con su función, de otra manera pueden ciclarse ocasionando inconsistencias.

### Conclusiones
me queda claro cómo funcionan los saltos y cuando es necesario utilizarlos y como es que deben de ser estructurados para que funcionen de acuerdo a nuestras necesidades.

## Práctica Conditional Jump
### Resumen
En esta práctica se muestra cómo funciona un salto condicional en ensamblador.

### Objetivo
Demostrar cómo funciona un salto cuando cumple con cierta característica.

### Introducción
los saltos condicionales en ensamblador tienen la función especifica de realizar el salto siempre y cuando se cumpla con una instrucción especifica, de lo contrario ignora el salto y sigue leyendo la estructura del programa.

### Metodología
![Screenshot from 2023-03-17 13-42-39](https://user-images.githubusercontent.com/111895507/226081146-0e059fdb-d55b-4c29-9000-fcb9c674628b.png)
![Screenshot from 2023-03-17 13-42-48](https://user-images.githubusercontent.com/111895507/226081149-ecb251c9-f163-41d6-8467-d38b2cefcde9.png)

* en la línea 3 el símbolo $ se utiliza porque es nativo de ensamblador y este determina donde se encuentra el mensaje dentro del arreglo.
* en la linea 14 se establece la etiqueta `jmp` que junto con la `etiqueta2` nos dice que una vez que el programa este leyendo linea a linea se va a saltar directamente a la `etiqueta2` sin tomar en cuenta  lo que haya en la `etiqueta1`.
* una vez que salta a la `etiqueta2` manda llamar el mensaje que contiene el mensaje2 y hace una llamada al sistema para mostrarlo a pantalla.
* en las lineas 32 a la 34 le dice al sistema que termine el programa.

### Resultados
![Screenshot from 2023-03-17 13-44-14](https://user-images.githubusercontent.com/111895507/226081174-0d7f9057-cd60-4602-845b-e160ef30a5ac.png)

Como resultado final obtuvimos que el sistema brinque inmediatamente a la `etiqueta2` y que muestre el mensaje que se le asigno al `mensaje2` que era "Etiqueta 2"

### Análisis
Analizando el funcionamiento de esta práctica puedo ver que los saltos deben utilizarse lógicamente para que cumplan con su función, de otra manera pueden ciclarse ocasionando inconsistencias.

### Conclusiones
me queda claro cómo funcionan los saltos y cuando es necesario utilizarlos y como es que deben de ser estructurados para que funcionen de acuerdo a nuestras necesidades.





