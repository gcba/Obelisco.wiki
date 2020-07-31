Dentro del proyecto, tenemos varios archivos para configurar las herramientas que utilizamos.

## Npm

El archivo `package.json` sirve para definir el nombre del paquete que se publica en [npm](http://npmjs.com/), las dependencias de otras librerías y diferentes scripts definidos para correr las pruebas, los linters o generar los archivos compilados.

## Storybook

En la carpeta `.storybook` que se encuentra en la raíz del proyecto, tenemos varios archivos para definir diferentes aspectos de el framework que usamos para presentar cada componente. Para conocer más sobre cómo configurarlo, podes ver la [documentación oficial](https://storybook.js.org/docs/configurations/overview/).

### Configuración general

En el archivo `main.ts` definimos 3 cosas principales:

- **Stories** especificamos en qué archivos van a estar las historias de los componentes.
- En **addons** podemos agregar diferentes funcionalidades complementarias que nos ayuden con tareas específicas. Storybook tiene una [lista oficial](https://storybook.js.org/addons/), o podemos usar alguno desarrollado por la comunidad.
- Por último tenemos la configuración de [webpack](https://webpack.js.org/), quien se encarga de unificar unificar y compilar los archivos de Storybook.

### Definiciones estéticas

En `manager.ts` podemos modificar los colores, nombre y logo de la interfaz.

### Contenedor de las historias

Los archivos `preview.ts`, `preview-head.html se utilizan para definir los archivos que se requieren como dependencia para que las historias se vean bien.

El archivo `preview.scs` tiene ciertos ajustes que sirven para mejorar la visualización de las historias, pero no se debe usar para modificar el estilo de los componentes en sí.

## Typescript

En el archivo `tsconfig.json` está la configuración del compilador de typescript. Para conocer más, recomendamos la [documentación oficial](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html).

## Visual studio code

En la carpeta `.vscode` tenemos un archivo que configura ciertos comportamientos de las extensiones que usamos para [los linters](formato-de-código).
