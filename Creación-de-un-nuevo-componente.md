Los componentes en Obelisco se componen de dos partes en el código:

1. **El css y javascript** del componente que van a definir cómo se ve y cómo se comporta.
2. **Las historias** que definen los diferentes casos de uso y se usan como base en Storybook.

Para lograr consistencia y optimizar el código del proyecto, recomendamos seguir los siguientes pasos al agregar nuevos componentes.

## 1. Entender los casos de uso

Todos los componentes, por más pequeños o complejos que sean, deben estar pensados para resolver una necesidad puntual del usuario como obtener información importante, entender el contexto, comprender un comportamiento o generar una acción.

Es importante que al diseñar el componente tengamos presentes las necesidades de los usuarios, tanto de quienes generan el contenido como de los que lo consumen.

> Para documentarlas, te recomendamos escribirlas en el issue del componente.

## 2. Diseñar la solución

Una vez que entendemos las necesidades, tenemos que definir cómo se va a estructurar y comportar. Para esto es importante seguir los lineamientos de tamaños, espacios y colores definidos en los estándares.

En el equipo de Experiencia Digital trabajamos con [Adobe XD](https://www.adobe.com/products/xd.html) para hacer este trabajo y nos basamos en las [fichas de componentes](fichas-de-componentes) para tener una estructura unificada.

Al estar basado en **Bootstrap 4**, el primer paso debe ser entender si alguno de los componentes ya existentes se ajustan a estas necesidades o debemos crear uno nuevo. De utilizar uno existe, especificarlo en las definiciones.

## 3. Implementar el código

Partiendo de las definiciones, vamos a generar el código necesario para este nuevo componente.
Si nos basamos en uno de Bootstrap, lo que vamos a hacer es importar esos estilos y hacer las modificaciones necesarias.

Bootstrap, al igual que Obelisco, está construido con [SASS](https://sass-lang.com/) y pensado para ser fácilmente modificable. Todos los componentes se construyen a partir de [variables](https://sass-lang.com/documentation/variables) que podemos redefinir y [mixins](https://sass-lang.com/documentation/at-rules/mixin) que nos ayudan a generar soluciones programáticas y evitar repeticiones de código.

> Te recomendamos leer la [documentación de Sass](https://sass-lang.com/guide) y jugar con algunos [ejemplos o tutoriales](https://www.w3schools.com/sass/) si nunca lo usaste.

Para terminar con un código lindo y simple seguí estos pasos:

### A. Creá un archivo para los estilos

Duplicá el archivo `_example.scss` que está en el directorio `src/sass/components/` con el nombre del componente nuevo.

Tené en cuenta que **todos los nombres en el código de obelisco se escriben en inglés** para seguir la convención de Bootstrap. Además, el archivo debe comenzar con guion bajo, esto define que es un **archivo parcial** el cual va a ser importado en otro. Por ejemplo, para los botones el archivo es `src/sass/components/_buttons.scss`.

### B. Modificá las variables de Bootstrap

Buscá [las variables](https://github.com/twbs/bootstrap/blob/main/scss/_variables.scss) de bootstrap que se usan para definir los diferentes aspectos del componente base y volvé a definirlas en el nuevo archivo que generaste.
Es importante que al hacerlo, **en este archivo no tengan el `!default` al final**.

**❗ Nunca modifiques las variables directamente en bootstrap**, siempre las pisamos para poder seguir actualizando las nuevas versiones que salgan.

### C. Seguí por los mixins

Si con las variables no podemos hacer todos los ajustes necesarios, podemos aprovechar que Bootstrap usa **mixins** para hacer varias definiciones. Esto nos permite modificar el código base sin romper nada y evitando tener cosas duplicadas.

Por ejemplo, cada color de los botones se define con el mixin [`button-variant`](https://github.com/twbs/bootstrap/blob/main/scss/mixins/_buttons.scss). Este mixin es como una función al que se le pasan variables y define las propiedades de cada color.

### D. Agregá código extra

Esta muchas veces es la solución más fácil, pero generalmente terminamos con mucho código que define los mismos parámetros varias veces.

Solamente si con los dos pasos anteriores todavía quedan cosas que no se ajustan a lo que queremos, vamos a agregar el código css necesario para terminar con los ajustes del componente.

## 4. Agregá las historias de Storybook

{Falta desarrollar}