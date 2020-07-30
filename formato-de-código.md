Para asegurarnos de que el código siga un formato de escritura consistente, usamos algunas herramientas que nos permiten hacer un chequeo automático e incluso acomodar automáticamente inconsistencias. 

Si queremos chequear que el código actual respete todas las reglas de estilo para todos los formatos de una sola vez, solo debemos correr:

```bash
npm run lint
```

> En caso de haber errores simples, como estar mal indentado o si falta un punto y coma, **al correr ese comando lo va a solucionar automáticamente**. Solamente falla si hay problemas graves que requieren de una persona para ser resueltas.

Este mismo script es el que se usa en la [integración continua](integración-continua) como chequeo antes de publicar el nuevo código.

## Código javascript y typescript

Obelisco está construido principalmente en typescript, pero algunos archivos de configuración usan javascript o json. Para todos estos lenguajes usamos [ESLint](https://eslint.org/).

Si queremos solamente correr este chequeo, en la carpeta del proyecto hay que correr:

```bash
npm run lint:typescript
```

La configuración de ESLint está definida en los archivos [eslintrc](/gcba/Obelisco/blob/master/.eslintrc) y [eslintignore](/gcba/Obelisco/blob/master/.eslintignore).

## Código Sass

Para los estilos, como el tipo de escritura y formato es bastante diferente, usamos la librería [Stylelint](https://stylelint.io/).

Si queremos solamente correr este chequeo, en la carpeta del proyecto hay que correr:

```bash
npm run lint:sass
```


### 
### [Prettier](https://prettier.io/) para estandarizar los estilos del código.
