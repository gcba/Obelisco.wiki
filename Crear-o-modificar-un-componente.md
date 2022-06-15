
Los componentes en Obelisco se componen de dos partes en el código:

1. **El css y javascript** que van a definir cómo se ve y cómo se comporta.
2. **Las historias** que definen los diferentes estados escritos en HTML.

Para lograr consistencia y optimizar el código del proyecto, recomendamos seguir los siguientes pasos.

## Entender los casos de uso

Todos los componentes, por más pequeños o complejos que sean, deben estar pensados para resolver una necesidad puntual del usuario como obtener información importante, entender el contexto, comprender un comportamiento o generar una acción.

Es importante que al diseñar el componente tengamos presentes las necesidades de los usuarios, tanto de quienes generan el contenido como de los que lo consumen.

> Para documentarlas, te recomendamos escribirlas en el issue del componente.

## Diseñar la solución

Una vez que entendemos las necesidades, tenemos que definir cómo se va a estructurar y comportar. Para esto es importante seguir los lineamientos de tamaños, espacios y colores definidos en los estándares.

En el equipo de Experiencia Digital usamos [Adobe XD](https://www.adobe.com/products/xd.html) para hacer este trabajo y nos basamos en las [fichas de componentes](https://gcba.github.io/estandares/componentes/web/) para tener una estructura unificada.

Al estar basado en [Bootstrap 4](https://getbootstrap.com/docs/4.6/getting-started/introduction/), el primer paso debe ser entender si alguno de los componentes ya existentes se ajustan a estas necesidades o debemos crear uno nuevo. De utilizar uno existe, especificarlo en las definiciones.

## Implementar el código para los estilos

Partiendo de las definiciones, vamos a generar el código necesario para este nuevo componente.
Si nos basamos en uno de Bootstrap, lo que vamos a hacer es importar esos estilos y hacer las modificaciones necesarias.

Bootstrap, al igual que Obelisco, está construido con [SASS](https://sass-lang.com/) y pensado para ser fácilmente modificable. Todos los componentes se construyen a partir de [variables](https://sass-lang.com/documentation/variables) que podemos redefinir y [mixins](https://sass-lang.com/documentation/at-rules/mixin) que nos ayudan a generar soluciones programáticas y evitar repeticiones de código.

> Te recomendamos leer la [documentación de Sass](https://sass-lang.com/guide) y jugar con algunos [ejemplos o tutoriales](https://www.w3schools.com/sass/) si nunca lo usaste.

Para terminar con un código lindo y simple seguí estos pasos:

### Creá un archivo para los estilos

Duplicá el archivo `_example.scss` que está en el directorio `src/sass/components/` con el nombre del componente nuevo.

Tené en cuenta que **todos los nombres en el código de obelisco se escriben en inglés** para seguir la convención de Bootstrap. Además, el archivo debe comenzar con guion bajo, esto lo define como un **archivo parcial** que va a ser importado en otro. Por ejemplo, para los botones el archivo es `src/sass/components/_buttons.scss`.

### Modificá las variables de Bootstrap

Buscá [las variables](https://github.com/twbs/bootstrap/blob/main/scss/_variables.scss) de bootstrap que se usan para definir los diferentes aspectos del componente base y volvé a definirlas en el nuevo archivo que generaste.
Es importante que al hacerlo, **en este archivo no tengan el `!default` al final**.

> **❗ Nunca modifiques las variables directamente en bootstrap**, siempre las pisamos para poder seguir actualizando las nuevas versiones que salgan.

### Seguí por los mixins

Si con las variables no podemos hacer todos los ajustes necesarios, podemos aprovechar que Bootstrap usa **mixins** para hacer varias definiciones. Esto nos permite modificar el código base sin romper nada y evitando tener cosas duplicadas.

Por ejemplo, cada color de los botones se define con el mixin [`button-variant`](https://github.com/twbs/bootstrap/blob/main/scss/mixins/_buttons.scss). Este mixin es como una función al que se le pasan variables y define las propiedades de cada color.

### Agregá código extra

Esta muchas veces es la solución más fácil, pero generalmente terminamos con mucho código que define los mismos parámetros varias veces.

Solamente si con los dos pasos anteriores todavía quedan cosas que no se ajustan a lo que queremos, vamos a agregar el código css necesario para terminar con los ajustes del componente.

## Implementar el código para la funcionalidad

Para en la mayoria de los casos vamos a depender de la funcionalidad de nos provee `bootstrap`, en ciertos casos, esta funcionalidad no aparece o no nos convence del 100% entonces habra que agregar una funcionalidad extra.

### Archivo para la funcionalidad

El archivo `obelisco.ts` que está en el directorio `src/js/`, es donde se encuentra toda la funcionalidad extra para obelisco.

## ¿Como se mide lafuncionalidad?

Una vez que el DOM este completamente cargado, vamos a medir la funcionalidad a base de clicks.


Podremos crear validaciones para saber a que elemento queremos hacer referencia, agregando un dataset en el html o simplemente con el nombre de su clase.
Que hay que tener en cuenta al momento de crear una nueva funcionalidad?

* Una vez que se termina la funcionalidad nueva hay que generar el build con el siguiente comando `npm run build:typescript` y probarlo con cualquier framework.
* Hay que estar seguro de que hagamos las validaciones para casos multiples y no solo para un unico caso, es decir, no podemos hacer una validacion si hay varios elementos html que contengan la misma clase de css o el mismo dataset.
* Nunca buscar, id, dataset por clase sin antes de hacer la validacion.
* Utilizamos funciones para que resulte mas prolijo a la hora de comprender el codigo.

## Agregar las historias de Storybook

Para poder representar el componente en [Storybook](https://storybook.js.org/), necesitamos identificar los diferentes estados o formas que tiene y generar una historia para cada uno.

Las historias son funciones que devuelven un elemento JSX, el cual va a ser renderizado. Se pueden usar tanto componentes de React como elementos HTML estáticos.

Para cada componente vamos a crear una carpeta en `src/components` con el nombre en  singular, en inglés y usando [pascal case](https://en.wikipedia.org/wiki/Camel_case). Por ejemplo `src/components/NavigationBar`.

### Historias

Dentro de la carpeta creamos un archivo con el nombre del componente y extensión `.stories.tsx`, donde vamos a definilas historias de Storybook. Podemos basarnos en [el ejemplo que tenemos en el repositorio](https://github.com/gcba/Obelisco/tree/master/src/components/Example).

[El archivo de ejemplo para las historias](https://github.com/gcba/Obelisco/blob/master/src/components/Example/Example.stories.tsx.not) explica las diferentes secciones, qué paquetes importar y cómo definir las diferentes historias. Si copiamos este mismo archivo y lo renombramos, tener en cuenta de eliminar el punto al final de la extención.

### Componente

Como explicamos antes, las historias pueden estar basadas solamente en HTML o usar un **componente de React**.
Recomendamos este último cuando un mismo componente tiene varios aspectos que lo hacen cambiar de diferentes formas, por ejemplo los botones que tienen diferentes tipos (primario, secundario, error), tamaños y estados.

> ❗ Los componentes que armamos con **React** en Obelisco son solamente para **ser representados en las historias** y **no deben ser usados en un proyecto real**.

El componente debe estar dentro de la carpeta que armamos con la extensión `.tsx`. Podemos utilizar como base [el componente de ejemplo](https://github.com/gcba/Obelisco/blob/master/src/components/Example/Example.tsx) que muestra cada sección del archivo y recomendamos leer [la documentación de React sobre componentes](https://reactjs.org/docs/components-and-props.html).