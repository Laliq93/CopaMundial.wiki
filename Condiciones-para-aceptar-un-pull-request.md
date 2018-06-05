### Aquí se tiene una página que explica como realizar un [Pull Request en Github](https://services.github.com/on-demand/github-desktop/es/push-pull-request-github-desktop):

***

Se descartarán peticiones que no cumplan con los mínimos requisitos como:

* Antes de cualquier pull request hacia develop es **OBLIGATORIO **hacer pull de develop y hacer un merge de develop actualizado a su rama
* No se deben subir archivos temporales.
* No se deben subir archivos autogenerados, como archivos de compilación o debug.
* Particularmente no se deben subir dependencias directamente al repositorio, para eso se usará _NuGET_ en el caso de C# y _NPM_ en el caso de angular, ambos leen de un archivo las dependencias y las instalan.
* No se permitirán subir archivos que afecten y/o modifiquen archivos pertenecientes a otra rama, en caso de que sea estrictamente necesario hacerlo deberá mencionar en el merge a los responsables de esa rama y ellos deberán indicar que están de acuerdo con el cambio.
* No se permitirán subir archivos que afecten directamente la compilación del proyecto en su totalidad.
* No se permitirán subir archivos que eliminen archivos en común (ej: GitIgnore).

***

Las peticiones se aceptarán 1 vez al día, en horarios entre **8:00PM y 10:00PM**. Estos horarios se modificarán cuando se acerque la fecha de la entrega.

Las peticiones pueden ser realizadas fuera de este horario, respetando que la aceptación se realizará en el horario antes expuesto **UNICAMENTE**.

***

## Inicialmente el repositorio se cerrará el **viernes 22 de junio a las 10:00 PM** momento en el cual empezara el proceso de QA. Esta fecha podría modificarse en caso de que la fecha de entrega se modificase.