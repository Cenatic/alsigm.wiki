#Cómo contribuir a AL SIGM en @github

Git, como herramienta de versionado, ha ganado mucha popularidad, pero además, la llegada de github como repositorio de código ofrecido como servicio a modo de SaaS, hay dudas sobre qué ha provocado más popularidad a qué, si git a github, o github a git, dejemos la discusión para otro momento :-). Por lo tanto no es raro que la mayoría de herramientas y librearías que usas en el día a día estén alojadas en github, lo que hace realmente valioso que se tengan al menos conocimientos rudimentarios de git, y más aún saber cómo poder contribuir con parches o cambios a tus proyectos preferidos.

Imagina que estás trabajando y encuentras un bug en una biblioteca, esta biblioteca está escrita en un lenguaje que conoces y decides dar un paso al frente y resolver el problema. Daremos por supuesto que conoces los comandos básicos de git y que ya tienes una cuenta creada y configurada en github para poder trabajar, si no es así, puedes consultar el libro [Pro git](http://git-scm.com/book/es/v1) para resolver cualquier tipo de duda al respecto.

##Creando un fork

El primer paso es crear un fork del repositorio sobre el quieres colaborar, los manteiners del proyecto a priori no confían en cualquier persona para aceptar sus contribuciones de código, por lo que si quieres hacer tus cambios necesitas primero crear un fork, que no es mas que crear una copia del repositorio en tu cuenta de github local en la cual tú tengas control total.

##Crea el fork en local

Supongamos que creaste un fork del repositorio de AL SIGM:https://github.com/Cenatic/alsigm, ahora deberás hacer un clone. ej:**git clone git@github.com:tuusuario/hardcodersmx.github.com**

| |Clona tu repositorio |
| ------------- |:-------------:|
| 1 | git clone git@github.com:tuusuario/cenatic/alsigm.github.com|

Con esto tendrás una copia local (clone) de tu fork en github, ya estamos casi listos para empezar a trabajar.

##Crea tu 'feature branch'

En este momento estás listo para corregir el bug, pero antes de ponerte a desarrollar hay algo más que deberías hacer. La mayoría de los proyectos, casi todos, prefieren que todos tus cambios los hagas en un 'feature branch', esto es, que crees una nueva rama de desarrollo para añadir tus cambios, esto es útil para aislar tus cambios de todo lo demás, y te puede ser útil si en medio del desarrollo encuentras algún otro bug. En lugar de dejar todo embarrado en la misma rama deberás crear una nueva rama para ese otro 'feature', así el mantainer del proyecto podrá aplicar los cambios individualmente.

_Recuerda siempre usar un nombre descriptivo para la rama que vas a crear._

| |Crea tu feature branch (Dentro de tu proyecto, ¡claro!) |
| ------------- |:-------------:|
| 1 | git checkout -b fix_issue_123|

El comando anterior crea la nueva rama y te cambiá a ella para que puedas trabajar.

##¡Realiza tus cambios!

Ahora sí, realiza todos los cambios que quieras, agrega al stage tus archivos y haz un commit con un mensaje descriptivo.

| |Ejemplo|
| ------------- |:-------------:|
| 1 | #Edita test1.foo|
| 2 | #Edita test2.foo|
| 3 | git add test1.foo test2.foo|
| 4 | git commit -m 'Added two test cases for feature 123'|

##Rebase

Este paso puede ser opcional dependiendo del tiempo que te haya llevado realizar tus cambios y del proyecto al que quieras contribuir.
Durante el tiempo que empleaste en crear tus cambios el desarrollo del proyecto original continuó, por lo que es muy probable que tengas que realizar un rebase, o mínimo un merge convencional, para que se puedan integrar tus cambios.
Para eso primero nos ocupamos de obtener todos los cambios que hayan ocurrido en el repositorio original.

| |Ejemplo|
| ------------- |:-------------:|
| 1 |Los nuevos cambios los integraremos sobre master |
    |y no sobre nuestro feature branch
    |git checkout master
    |Para obtener los nuevos cambios ocupamos agregar un "remote" para que git
    |pueda localizar el repositorio convencional, usualmente al remote que apunta al
    |repositorio tradicional se le llama mainstream
    |git remote add mainstream git@github.com:hardcodersmx/hardodersmx.github.com

Posteriormente bajamos todos los cambios, si hiciste caso y no desarrollaste nada 
sobre master no deberías de tener ningún problema ni conflicto.
git pull mainstream master

Ya que contamos con todos los nuevos cambios en el repositorio es hora de hacer un rebase, al hacer un rebase aplicamos todos los commits que se encuentren en mainstream (master) y no en nuestra feature branch, para posteriormente aplicar el commit de nuestra rama al último, como si fuera el último cambio que se hubiera realizado. Recomendamos leer 3.6 Git Branching - Rebasing para comprender completamente este paso.

| |Hacer el rebase|
| ------------- |:-------------:|
| 1 |_Primero nos regresamos a nuestro feature branch_|
    |git checkout fix_issue_123
    |
    |_Para hacer el rebase desde master a nuestra rama actual_
    |git rebase master
    
Si llega a ocurrir cualquier conflicto en este punto tenemos que corregirlo y continuar con el proceso.

##Subir cambios

Todo esta listo, el problema es que nadie mas que tu puede ver tus cambios, es hora de subir tus cambios a github.

| |push a origin|
| ------------- |:-------------:|
| 1 |_Necesitamos subir nuestro feature branch a github para que el mundo lo vea_|
    |git push origin fix_issue_123|

##Pull request

Ahora tan solo tienes que ir a github, cambiar a tu feature branch y hacer el pull request. Recuerda poner un mensaje entendible y conciso sobre qué se trata. Después de eso tan solo falta darle seguimiento y esperar a que se apruebe.

##Aclaración

No todos los proyectos de software se manejan de la misma manera, algunos pueden requerir un rebase mientras otros no, e incluso algunos pueden tener otro mecanismo distinto al pull request, recuerda siempre buscar si el proyecto tiene algún lineamiento para el contribuidor.

_Para una lectura mucho más profunda y detallada sobre git y github recomendamos las lecturas de los siguientes textos:_

1.- [Aprende Git...y de paso github](http://www.amazon.es/Aprende-Git-y-camino-GitHub-ebook/dp/B00K515GL2/ref=sr_1_2?s=digital-text&ie=UTF8&qid=1427101527&sr=1-2)

2.- [Git](http://git-scm.com/book/es/v1)