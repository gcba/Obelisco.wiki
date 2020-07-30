Para asegurarnos de que el código siga un formato de escritura consistente, usamos algunas herramientas que nos permiten hacer un chequeo automático e incluso acomodar automáticamente inconsistencias. 

Si queremos chequear que el código actual no tenga errores de escritura y respete las reglas de estilo para todos los formatos de una sola vez, solo debemos correr:

```bash
npm run lint
```

> En caso de haber errores simples, como estar mal indentado o si falta un punto y coma, **al correr ese comando lo va a solucionar automáticamente**. Solamente falla si hay problemas graves que requieren de una persona para ser resueltas.

Este mismo script es el que se usa en la [integración continua](integración-continua) como chequeo antes de publicar el nuevo código.

## Código javascript y typescript

Obelisco está construido principalmente en typescript, pero algunos archivos de configuración usan javascript o json. Para todos estos lenguajes usamos [ESLint](https://eslint.org/), el cual corrobora que no haya errores de escritura.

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

La configuración de Stylelint está definida en el archivo [stylelintrc](/gcba/Obelisco/blob/master/.stylelintrc).

## Formato de estilo

Además de asegurarnos de no tener errores, queremos que nuestro código sea bello como una obra de arte renacentista. Ponele.

Para esto usamos [Prettier](https://prettier.io/), el cual se suma a los dos anteriores asegurar la consistencia en indentado, cantidad de caracteres por línea, tipo de comillas que se usan y un largo etcétera.

para estandarizar los estilos del código.

## Integración con editores

En caso de utilizar [VScode](https://code.visualstudio.com/) como editor de código, recomendamos instalar las extensiones de [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint), [Stylelint](https://marketplace.visualstudio.com/items?itemName=Daosro.stylelint) y [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode).

El proyecto está configurado para que se corran estos chequeos cada vez que se guardan los cambios, corrigiendo automáticamente los errores o inconsistencias y evitándonos subir código que no corra bien.
