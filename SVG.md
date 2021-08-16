**SVG (Scalable Vector Graphics) es un dialecto que describen gráficos vectoriales (qué formas componen un gráfico y cuáles son los atributos de cada forma)**. 

En los gráficos vectoriales podemos encontrarnos con lineas rectas, líneas quebradas, círculos, elipses, rectángulos, polígonos simples y trazados complejos, formas que serán descritas con los atributos correspondientes a su geometría:

```
<line x1="0" y1="0" x2="200" y2="200" />

<polyline points="20,20 40,25 60,40 80,120 120,140 200,180" />

<circle cx="50" cy="50" r="40" />

<ellipse cx="50" cy="50" rx="30" ry="50" />

<rect width="50" height="50" />

<polygon points="200,10 250,190 160,210" />

<path d="M150 0 L75 200 L225 200 Z" />
```

Estas formas también pueden ser afectas mediante [CSS](https://github.com/profesorfaco/dno075-2021-2/wiki/CSS), con propiedades particulares, distintas de las que afectan al contenido del [HTML](https://github.com/profesorfaco/dno075-2021-2/wiki/HTML), así, por ejemplo, podría agregar la clase `enrojecido` como atributo en un círculo, y este se pintaría de rojo con un borde negro de 1 pixel de ancho. 

```
.enrojecido{
  fill: red;
  stroke:black;
  stroke-width:1px;
}
```

No confundamos las propiedades `fill` y `stroke` con `color` y `border`; las dos primeras pueden afectar a elementos gráficos en el SVG, mientras que las dos últimas pueden afectar a elementos HTML.

Esta regla de [CSS](https://github.com/profesorfaco/dno075-2021-2/wiki/CSS) podría afectar al elemento gráfico si se incrusta, vincula o importa en la cabeza del documento HTML que contendrá al SVG, y también lo puede afectarlo si se le incluye dentro del mismo SVG:

```
<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100">
<style>
.enrojecido{ fill: red; stroke:black; stroke-width:1px; }
.enrojecido:hover{fill: pink; transform: scale(110%) translate(-5%,-5%); transition: all ease .5s;}
</style>
<circle cx="50" cy="50" r="40" class="enrojecido"/>
</svg>
```

En el ejemplo recién presentado tenemos dos reglas de [CSS](https://github.com/profesorfaco/dno075-2021-2/wiki/CSS), la primera tiene como selector a cualquier elemento de clase "enrojecido" y la segunda tiene como selector a cualquier elemento de la misma clase para cuando el mouse le pasa por encima. En la segunda regla se usan las propiedades CSS [transform](https://developer.mozilla.org/es/docs/Web/CSS/transform) y [transition](https://developer.mozilla.org/es/docs/Web/CSS/transition).

En el SVG tenemos un elemento gráfico de clase "enrojecido", que se ubica justo al centro, esto por sus atributos y los atributos del SVG; noten que el `circle` tiene su centro horizontal (`cx`) en 50 y su centro vertical (`cy`) en 50, mientras el `svg` tiene un ancho de 100 y alto de 100, que se mantienen  por su `viewBox`.

Cuando creamos un SVG con un editor de gráfica vectorial como Adobe Illustrator, en la revisión del código podrán encontrar un CSS que define las propiedades visuales de los elementos gráficos a través de selectores tales como `.st0`, `.st1`, `.st2`, etc. 

Conviene acotar que el código que resulta de guardar o exportar un SVG desde Adobe Illustrator no es tan pulcro, y podría limpiarse con el uso de algunas herramientas en línea:

- https://www.svgminify.com/

- https://jakearchibald.github.io/svgomg/

- https://petercollingridge.appspot.com/svg-optimiser

Entre la gráfica vectorial descrita en el SVG podemos vincular gráficos rasterizados (imágenes de mapa de bits), para dibujar sobre ellos y/o enmascararlos. Lo clave es saber mantener el vínculo en algún lugar donde siempre pueda encontrarse (nunca perdido entre carpetas de escritorio). 
