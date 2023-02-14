# Practica 1 introducción practica al lenguaje ensamblador.

## Resumen
En la primera practica de esta unidad fue necesario instalar algunos paquetes desde la terminal del Linux los cuales eran necesarios para poder empezar a programar en Ensamblador, así mismo, instalamos Visual Studio Code para así poder realizar el primer "hola mundo" en este lenguaje.

## Objetivo
configurar nuestro sistema operativo para poder conocer y trabajar con ensamblador.

## Introducción
El principal motivo para el cual se vio comando básicos en la terminal de Linux es para familiarizarnos con ellos y saber como poder realizar nuestras prácticas y trabajos de una manera más fluida.

## Metodología
lo primero que debemos de realizar es abrir la terminal de Linux y ejecutar el siguiente comando `sudo apt install nasm`. NASM es un ensamblador libre para la arquitectura x86. Este se utiliza para traducir código ensamblador a lenguaje máquina.
![Screenshot from 2023-02-13 21-08-52](https://user-images.githubusercontent.com/111895507/218648764-1cbf6c2e-06c7-47e7-bfbe-b5011ae45fb5.png)

el siguiente comando que se utilizo fue `sudo apt-get install build-essential` que es un paquete que contiene herramientas necesarias para la creación, compilación e instalación de programas.
![Screenshot from 2023-02-13 21-10-59](https://user-images.githubusercontent.com/111895507/218649671-4faf1cdf-9167-4cbe-8a11-1009f73af0ee.png)

Después de ejecutar los comandos anteriores y esperar a que se terminaran de descargar los paquetes necesarios, se procedió a instalar Visual Studio Code e instalar la extensión x86 and x86_64 Assembly para poder trabajar mejor la sintaxis del lenguaje ensamblador.
![Screenshot from 2023-02-13 21-06-22](https://user-images.githubusercontent.com/111895507/218650832-1c951bcd-c55a-408e-a2fe-de47d851eb2b.png)

Ahora sí, es momento de empezar a escribir el primer código en ensamblador para obtener nuestro primer "Hola mundo"
![Screenshot from 2023-02-13 20-31-35](https://user-images.githubusercontent.com/111895507/218651592-2b018a1d-6b74-4355-bb95-9f3c816fc2b9.png)
 Para poder ejecutarlo utilizaremos los siguientes códigos que serán ejecutados en la misma terminal de Visual Studio Code:
1. `nasm -f elf64 Practica1.asm`
2. `ld -o Practica1 Practica1.o`
3. `./Practica1 ` 

## Resultados
Como resultado final obtuvimos el mandar a pantalla un mensaje el cual sería nuestro "Hola mundo"

## Análisis
De principio si puede ser algo confuso sin embargo creo que la obtención de los resultados esperados refleja el que si se está cumpliendo con el objetivo de conocer el entorno en el cual estaremos trabajando de aquí en adelante.

## Conclusiones
Si bien puede ser fácil de entender o de digerir la información puesto que apenas vamos comenzando con lo practico si debo recalcar que al principio me costó puesto que no pude estar el día de la realización de la práctica y aunque es algo sencillo si es muy fácil perderse, hoy lo acabo de comprobar, sin embargo creo que pude comprender como se va a trabajar con este nuevo lenguaje así mismo espero poder aprender más durante el transcurso del semestre.

## Referencias
Burn, I. (2022, 17 mayo). Ensamblador NASM: qué es y cómo utilizar en Linux y Windows. https://es.ccm.net/ordenadores/programacion/2206-compilar-un-programa-ensamblador-con-nasm/

Garai, J. (2011, 15 septiembre). Instalar las Build Essential en Ubuntu. nireleku. https://www.nireleku.com/2011/09/instalar-las-build-essential-en-ubuntu/

BraisJorge. (2016, 3 noviembre). Ubuntu para Principiantes | El Terminal. YouTube. https://www.youtube.com/watch?v=3JDNfx8t9kA




