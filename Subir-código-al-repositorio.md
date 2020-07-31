En Obelisco trabajamos con [git flow](https://nvie.com/posts/a-successful-git-branching-model/#supporting-branches) utilizando diferentes ramas para trabajar en cada componente o funcionalidad que querramos agregar.

### Cómo realizar los cambios

1. Clonalo localmente.
2. Creá una nueva rama con un nombre descriptivo separando las palabras con guiones, por ejemplo `barra-de-navegacion`.
3. Subí esa rama al repositorio.

Para más detalles, [consultá la guía de github](https://docs.github.com/es/github/collaborating-with-issues-and-pull-requests/about-pull-requests).

Una vez que tengamos los cambios listos en la rama, vamos a crear un **pull request** para agregar los cambios a la rama `master`.

### Proceso de aprobación de un PR

1. Deben pasar todos los chequeos automáticos.
2. otro miembro del equipo debe hacer revisión del código y aprobarlo.
3. Si los cambios implican una modificación visual en algún componente, se debe corroborar aprobar desde Chromatic.

Una vez realizados estos pasos, y considerando que no haya conflictos, se va a aceptar el pull requesto aplicando los cambios en la rama `master`.

> Siempre asignar los PRs a los issues correspondientes.
