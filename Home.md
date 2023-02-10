# LENGUAJES DE INTERFAZ 078CA
## UNIDAD 1
### 1.1 Importancia de la programación en lenguaje ensamblador.
La importancia del lenguaje ensamblador es principalmente que se trabaja directamente con el microprocesador; por lo cual se debe de conocer el funcionamiento interno de este, tiene la ventaja de que en él se puede realizar cualquier tipo de programas que en los lenguajes de alto nivel no lo pueden realizar. Otro punto sería que los programas en ensamblador ocupan menos espacio en memoria.

Este lenguaje permitirá adentrarnos al estudio del hardware de una PC. Así mismo, proporciona las herramientas para tomar control sobre todo lo que la computadora realiza físicamente. Es importante como se puede ver, el Lenguaje Ensamblador es directamente traducible al Lenguaje de Máquina, y viceversa; simplemente, es una abstracción que facilita su uso para los seres humanos.

![image_processing20220304-582213-1c4wrlp](https://user-images.githubusercontent.com/111895507/217980477-460a53f4-2a94-4e83-9187-cf3c1e5877a5.png)

### 1.2 El procesador y sus registros internos.
![image](https://user-images.githubusercontent.com/111895507/217980872-e627c335-be90-40f7-b0b5-a73b4bed59d1.png)

un registro es una memoria de alta velocidad y poca capacidad, integrada en el microprocesador, que permite guardar transitoriamente y acceder a valores muy usados, generalmente en operaciones matemáticas.

La CPU contiene un conjunto de localidades de almacenamiento temporal de datos de alta velocidad llamada registro. Algunos de los registros están dedicados al control, y solo la unidad de control tiene acceso a ellos. Los registros restantes son los registros de uso general y el programador es el usuario que tiene acceso a ellos. alguno de estos registros describen la forma en la que se emplean algunas instrucciones en ensamblador, por ejemplo:

![image](https://user-images.githubusercontent.com/111895507/217984082-50095d25-f8fe-4079-8c4b-054502691e72.png)

### 1.3 La memoria principal (RAM)
![image](https://user-images.githubusercontent.com/111895507/217998907-ddaa1a0b-94c2-484f-a23e-ae509bc33a88.png)

La memoria RAM es la memoria principal de un dispositivo, esa donde se almacenan de forma temporal los datos de los programas que estás utilizando en este momento. Sus siglas significan Random Access Memory, lo que traducido al español sería Memoria de Acceso Aleatorio, y es un tipo de memoria que te puedes encontrar en cualquier dispositivo, desde ordenadores de sobremesa hasta teléfonos móviles.

La memoria RAM tiene dos características que la diferencian del resto de tipos de almacenamiento. Por una parte tiene una enorme velocidad, y por otra los datos sólo se almacenan de forma temporal. Esto quiere decir que cada vez que reinicies o apagues tu ordenador, lo normal es que los datos que haya almacenados en la RAM se pierdan.

Existen dos tipos de memoria RAM: 
* Las memorias de tipo DDR (Double Data Rate) se caracterizan por ser capaces de llevar a cabo dos operaciones en cada ciclo de reloj.
* Las memorias de tipo SDR (Single Data Rate) que solo ejecutan una operación de lectura o escritura.
![image](https://user-images.githubusercontent.com/111895507/218000034-f552d3e6-befb-4210-89e0-70151f644975.png)

### 1.4 El concepto de interrupciones.
Una interrupción es el rompimiento en la secuencia de un programa para ejecutar un programa especial llamando una rutina de servicio cuya característica principal es que al finalizar regresa al punto donde se interrumpió el programa. Dentro de una computadora existen dos clases de interrupciones:
* Interrupciones por software: Son aquellas programadas por el usuario, es decir, el usuario decide cuando y donde ejecutarlas, generalmente son usadas para realizar entrada y salida. 
* Interrupciones por hardware: Son aquellas que son provocadas por dispositivos externos al procesador su característica principal es que no son programadas, esto es, pueden ocurrir en cualquier momento en el programa.

### 1.5 Llamadas a servicios del sistema.
![image](https://user-images.githubusercontent.com/111895507/218004307-47a7765b-2253-4b23-8cab-46af8332b0ce.png)

Es el mecanismo usado por una aplicación para solicitar un servicio al sistema operativo.

Cuando una llamada al sistema es invocada, la ejecución del programa que invoca es interrumpida y sus datos son guardados, normalmente en su PCB (Bloque de Control de Proceso del inglés Process Control Block), para poder continuar ejecutándose luego. El procesador entonces comienza a ejecutar las instrucciones de código de alto nivel de privilegio, para realizar la tarea requerida. Cuando esta finaliza, se retorna al proceso original, y continúa su ejecución. 

### 1.6 Modos de Direccionamiento.

Los llamados modos de direccionamiento son las diferentes maneras de especificar en informática un operando dentro de una instrucción en lenguaje ensamblador. Un modo de direccionamiento especifica la forma de calcular la dirección de memoria efectiva de un operando mediante el uso de la información contenida en registros y / o constantes, contenida dentro de una instrucción de la máquina o en otra parte, algunos tipos de direccionamiento serian: 
* Direccionamiento inmediato
* Direccionamiento directo
* Direccionamiento de registro
* Direccionamiento indexado
* Direccionamiento indirecto

![image](https://user-images.githubusercontent.com/111895507/218006161-a485d2e1-b8f8-4310-80bb-42932c81b494.png)

### 1.7 Proceso de ensamblado y ligado.
![image](https://user-images.githubusercontent.com/111895507/218007801-f0d6903e-dac8-4524-966b-310d716e08f3.png)

Para poder crear un programa se requieren varias herramientas: 
Primero un editor para crear el programa fuente. Segundo un compilador que no es más que un programa que "traduce" el programa fuente a un programa objeto. Y tercero un enlazador o linker, que genere el programa ejecutable a partir del programa objeto. El editor puede ser cualquier editor de textos que se tenga a la mano, como compilador utilizaremos el MASM (macro ensamblador de Microsoft) ya que es el más común, y como enlazador utilizaremos el programa link.
 
La extensión usada para que MASM reconozca los programas fuente en ensamblador es .ASM; una vez traducido el programa fuente, el MASM crea un archivo con la extensión .OBJ, este archivo contiene un "formato intermedio" del programa, llamado así porque aún no es ejecutable pero tampoco es ya un programa en lenguaje fuente. El enlazador genera, a partir de un archivo .OBJ o la combinación de varios de estos archivos, un programa ejecutable, cuya extensión es usualmente .EXE aunque también puede ser .COM, dependiendo de la forma en que se ensambló.

### 1.8 Desplegado de mensajes en el monitor.
![image](https://user-images.githubusercontent.com/111895507/218013635-5dd5438c-875e-408a-8b3e-d9c5991ef453.png)

Para poder desplegar mensajes en lenguaje ensamblador primero debemos conocer la estructura del programa en ensamblador.
este  cuenta con: 
* Comentarios: Ya que un comentario aparece solo en un listado de un programa fuente en ensamblador y no genera código de máquina, puede incluir cualquier cantidad documentarios sin afectar el tamaño o la ejecución del programa ensamblado.
* Palabras  reservadas:Ciertas palabras en lenguaje ensamblador están reservadas para sus propósitos propios, y son usadas solo bajo condiciones especiales.
* Identificadores: Un identificador es un nombre que se aplica a elementos en el programa. Los dos tipos de identificadores son: nombre, que se refiere a la dirección de un elemento de dato y etiqueta, que se refiere a la dirección de una instrucción.













