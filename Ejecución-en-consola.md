Una vez que sepa que tiene una versión de JAVA funciona en su equipo doble click en el archivo JAR
y se abrirá el programa.

Ante usted aparecerá una ventana de consola (CMD en Windows, Terminal el Linux) en que saldrá un
mensaje:

`Ejecutando automáticamente... (Introduzca comando)`

`Introduzca Q para salir`

El programa estará arrancado desde ese momento esperando que usted introduzca un comando o pulse
la tecla Q para acabar dicha ejecución

El comando a introducir tendrá la siguiente sintaxis:

**`nombreArchivoDeEntrada.tipoDeArchivoDeEntrada nombreArchivoDeSalida`**

O de forma alternativa:

**`nombreArchivoDeEntrada tipoEntrada nombreArchivoDeSalida tipoArchivoDeSalida`**

A modo de ejemplo:

`>preguntas.git preguntasTransformadas.json`

Una vez introducido dicho comando el programa leerá las preguntas, verificará su formato y
sintaxis y en caso afirmativo lo transformara a formato JSON y lo introducirá en la base de datos
MongoDB, en caso negativo mostraría mensajes de error para que se subsane el error al introducir el
comando o al escribir el fichero de preguntas de entrada.

La base de datos MongoDB necesita ser inicializada, de acuerdo al documento que se adjunta
en el mismo fichero.


|[Anterior: Instalación y verificación de Java](Instalación y verificación de Java) | [Próximo: Ejecución desde Eclipse](Ejecución desde Eclipse)|
|---|---|