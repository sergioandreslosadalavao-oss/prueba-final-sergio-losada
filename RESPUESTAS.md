## a. ¿Qué diferencia hay entre fork, clone y rama?

Fork: Copia independiente de un repositorio remoto en tu propia cuenta (en la nube, como GitHub/GitLab). Sirve para proponer cambios a proyectos ajenos sin tener permisos directos de escritura.

Clone: Descarga local completa (archivos e historial) de un repositorio remoto a tu computadora.

Rama (branch): Línea paralela de desarrollo dentro de un mismo repositorio para trabajar en funcionalidades o arreglos sin alterar la rama principal.

## b. ¿Cuándo se usa git revert y cuándo git reset --soft ?

git revert: Se usa en ramas compartidas/públicas. Crea un nuevo commit que deshace los cambios de un commit anterior sin borrar el historial.

git reset --soft: Se usa en trabajo local antes de subir cambios (push). Mueve el puntero HEAD hacia atrás, deshaciendo los commits elegidos pero manteniendo los archivos listos en el área de preparación (staging).

## c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y
si se corrige un error?

Si se agrega una funcionalidad nueva seria la version 1.3.0, pero si se corrige solo un error, entonces pasaria a ser la version 1.2.1

## d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?

El pull request funciona como una tarea enviada para que otro integrante califique y valide que se resolvio,para seguido de esto, poder fusionar, o hacer merge


## e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?

Generalmente se evita los archivos que manejen credenciales impoortes, como los .env que manejan contraseñas, usuarios, etc...
 
