GitHub es una manera muy efectiva de colaborar en proyectos de programación ya que te proporciona un lugar para que cualquier persona con una conexión a Internet pueda tener un medio para poder compartir código con el mundo de forma gratuita (además de las excelentes herramientas que ofrece GitHub cómo las de inspección de código y visualización del historial de “commits“). GitHub ha sido adoptado por muchos proyectos grandes de código abierto (Open Source) como su lugar principal para la colaboración y la contribución.

Pero, ¿cómo te puedes unir y contribuir a un proyecto? Claro, primero debes saber cómo usar Git para registrar (track) cambios en los archivos y subir (push) esos archivos a un servidor. Pero además hay grandes beneficios que obtienes al involucrarse en proyectos grandes de código abierto y GitHub es sin duda el mejor lugar para empezar. En esta guía, vamos a hablar de algunas reglas para colaborar en proyectos de código abierto, y te darán el conocimiento y la intuición que necesitas para involucrarte.

##Comienza con pequeñas contribuciones

Una de las cosas más importantes para entender cuando empezar con la colaboración en proyectos de código abierto es reconocer tu papel. A menudo, hay un montón de cosas que tú como desarrollador puedes hacer que no implican ser un programador muy inteligente. De hecho, el miedo de ser un mal programador es a menudo una razón por qué las personas no se involucran en proyectos de código abierto, para empezar. No tengas miedo de empezar poco a poco: en lugar de tratar de arreglar un error importante o reescribir un módulo completo, trata de encontrar cosas como las deficiencias de documentación o pruebas entre dispositivos y parches, o incluso simples errores de sintaxis y gramática (como este en GitHub del usuario mzgol).

Este tipo de tareas son una buena manera de abrirte las puertas como un colaborador del proyecto, sin tratar de tomar más de lo que puedes manejar. Inscríbete al sitio CodeTriage para conseguir Problemas en proyectos de GitHub que son enviados automáticamente a tu bandeja de entrada. Si llega algún problema a tu bandeja de entrada y te sientes seguro de que puedes asumir, trabajar en él y enviar un pull request. (Más abajo en este artículo hablaremos de cómo hacerlo).

##Aprende el ecosistema del proyecto

La mayoría de los proyectos de código abierto han adoptado un conjunto de convenciones, cómo un esfuerzo para hacer más eficaz la colaboración. Esto puede incluir un vocabulario específico, una forma de contribuir y dar formato a mensajes de los commits, un cierto ritmo de colaborar que los contribuyentes han aceptado, o incluso normas sintácticas que se han establecido. Antes de tratar de involucrarte con un proyecto, lee todos los documentos relacionados con estas cosas. Por ejemplo, GitHub ha estandarizado un archivo llamado CONTRIBUTING.md (échale un vistazo a las directrices para involucrarse con jQuery, y tómalo cómo ejemplo). Estas guías son mantenidas por las personas que también mantienen el código base y la rama principal.

Otra forma de entender el ecosistema de un proyecto es simplemente mirar el código base existente y el git log. Leyendo los mensajes de los commits y buscando el estilo del código se puede decir mucho acerca de un proyecto. Lee la documentación del proyecto, y adopta el vocabulario usado para que tus contribuciones mantengan la continuidad y tengan una voz similar.

Una vez que eres parte del ecosistema cultural del proyecto, ¿cómo contribuyes realmente con código?

##El flujo de trabajo de los “pull-request” para contribuir con código

El flujo de trabajo para contribuir código puede parecer intimidante al principio. Pero la cosa más importante que debes recordar es seguir las pautas y normas señaladas por el proyecto en el que estás trabajando (como ya hemos comentado). El flujo de trabajo general que soporta GitHub es bastante simple.

* Haz un fork del repositorio a tu propia cuenta en GitHub.
* Clona el repositorio de tu cuenta a tu computadora local.
* Crea una rama nueva con el tema en cuestion y haz los cambios.
* Haz un push de tu rama hacia tu fork.
* Usa el visor de diferencias (Diff Viewer) de GitHub para crear un pull request a través de una discusión.
* Haz los cambios solicitados.
* El pull request es combinado (por lo general en la rama master) y la rama del tema se elimina del upstream en el repositorio de destino.

Dentro de este flujo de trabajo puedes ver muchas variaciones de un determinado proyecto a otro. Por ejemplo, los estándares para nombrar ramas temáticas varían. Algunos proyectos utilizan los estándares como bug_345, donde 345 es el ID # del issue en GitHub que ha sido presentado. Algunos proyectos prefieren mensajes de commit más cortos que otros.

A continuación se presenta la explicación de los comandos de cada uno de los 7 pasos del flujo de trabajo para contribuir con código.

###- Paso 1: Haz un fork

En el sitio de Github en la página del repositorio presiona el botón Fork.

![](http://techtastico.com/files/2013/08/1-hacer-un-fork.jpg)
![](http://techtastico.com/files/2013/08/2-haciendo-un-fork.jpg)

###Paso 2: Clona el repositorio

Clona el repositorio usando la URL que está en el sidebar:

| git@github.com:carlosleopoldo/bootstrap.git        |
| ------------- |:-------------:| -----:|

![](http://techtastico.com/files/2013/08/3-Clonando-en-GitHub.jpg)

###Paso 3: Añade el upstream remoto

Cambiate dentro de la carpeta del repositorio clonado y después en este punto, puedes añadir el upstream remoto:

| cd bootstrap         |
| ------------- |:-------------:| -----:|
| git remote add upstream git@github.com:twbs/bootstrap.git      |



| cd bootstrap 
| git remote add upstream git@github.com:twbs/bootstrap.git 
| ------------- |:-------------:| -----:|


