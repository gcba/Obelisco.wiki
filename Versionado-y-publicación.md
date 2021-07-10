[![Versión de Obelisco en npm](https://img.shields.io/npm/v/@gcba/obelisco?label=Obelisco%20en%20npm&logo=npm)](https://www.npmjs.com/package/@gcba/obelisco)

Obelisco se publica automáticamente a [npm](https://www.npmjs.com/package/@gcba/obelisco) cada vez que se sube un nuevo cambio.

Para el manejo de versiones usamos [semantic release](https://github.com/semantic-release/semantic-release).
Esto nos permite olvidarnos de definir las versiones y remueve la discreción de las emociones humanas, siguiendo estrictamente la especificación del [versionado semántico](https://semver.org/).

Cada vez que se agregan commits a la rama `master`, se ejecuta como parte de la integración continua y lee los mensajes para definir el nuevo número de versión.
**Todos los commits deben tener alguno de estos prefijos** que ayudan a identificar qué tipo de cambios hacen.

- **feat**: Una nueva funcionalidad
- **fix**: Arregla un error
- **docs**: Cambios únicamente en la documentación
- **style**: Cambios que no afectan la funcionalidad del código (espacios, formato, agrega puntos y coma, etc). **No confundir con cambios en el css.**
- **refactor**: Un cambio de código que no agrega funcionalidades ni arregla errores
- **perf**: Cambios que mejoran la performance
- **test**: Cambios únicamente en los tests
- **chore**: Cambios en el proceso de build o herramientas auxiliares que no hacen a las funcionalidades del sistema