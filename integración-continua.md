![Deploy storybook](https://github.com/gcba/Obelisco/workflows/Deploy%20storybook/badge.svg?branch=master)

Obelisco tiene tests automáticos e integración continua utilizando las acciones de github tanto al crear Pull Requests como al hacer unificar los cambios en la rama `master`. En la [sección acciones](https://github.com/gcba/Obelisco/actions) se pueden ver estos dos flujos de trabajo.

## Al crear un nuevo Pull Request
Cada vez que se genera un nuevo PR, se corren los siguientes chequeos automáticos para corroborar que los cambios no tengan modificaciones inesperadas.

- **linter** para corroborar que los cambios sigan los lineamientos de estilos de código.
- **Tests de chromatic** para verificar si hay cambios visuales.

Con cada commit a la rama del PR, se vuelven a correr los tests y se actualizan las validaciones.

## Al hacer un merge o commit en la rama master
Cuando el PR está aprobado y se aplican los cambios en la rama principal, se corre el siguiente proceso:

1. Corrobora el formato del código con el **linter**.
2. Corre las pruebas automáticas de **chromatic** para chequear que los cambios estén aprobados.
3. Genera el build de la nueva versión.
4. Publica los cambios en [la web pública](https://gcba.github.io/Obelisco/).
5. Si hay cambios, define el nuevo número de versión y lo [publica a npm](versionado-y-publicación).