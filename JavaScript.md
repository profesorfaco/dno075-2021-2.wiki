**JavaScript es un lenguaje de programación con el que se pueden escribir secuencias de instrucciones con las que una computadora realizará una tarea determinada desde y para una página web**. 

Por ejemplo, con JavaScript puedo preguntarle al computador qué hora es, para saludar a quien visite con un *Buenos días*, *Buenas tardes* o *Buenas noches*

```
<script>
var laHora = new Date().getHours();
var elSaludo;
if (5 < laHora && laHora < 12) {
    elSaludo = "Buenos días";
} else if (11 < laHora && laHora < 21) {
    elSaludo = "Buenas tardes";
} else {
    elSaludo = "Buenas noches";
}
console.log(elSaludo);
</script>
```
Pueden copiar lo contenido entre etiquetas `<script>` y `<script>`, sin incluirlas, luego abrir la [consola de su navegador](https://wise.com/es/help/articles/2954851/como-abrir-la-consola-de-tu-navegador) y pegar allí el código. Después de presionar la tecla *Enter* lo verán funcionar. 

Otros lenguajes que se explican en este wiki son descriptivos. Esta diferencia exige pasar desde estructuras básicas para describir (como el elemento HTML o la regla CSS) hacia estructuras más complejas para instruir. Aquí podrían considerarse, por ejemplo, las: 

- [declaración de variables y tipos de datos](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Grammar_and_Types);
- [declaraciones de control de flujo](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Control_flow_and_error_handling); y
- [declaraciones para bucles](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Loops_and_iteration)

Para no perderse en detalles, conviene saber que el modo de escribir una secuencia de instrucción en JavaScript dependerá de su propia lógica, la *library* (biblioteca) en la que nos apoyemos o el *framework* (marco de aplicaciones) en el que se pueda basar todo el trabajo. 

Aquí podemos imaginar que una *library* es como una selección de ingredientes listos para poder preparar determinado tipo de comida sin necesidad de ser cocinero experto. Pero el *framework* se parece más a una cocina:

- Hay *libraries* de JavaScript tales como [charts.js](https://www.chartjs.org/) con las que podemos hacer gráficos interactivos. Hay otras como [leaflet.js](https://leafletjs.com/) y [kartograph.js](https://kartograph.org/docs/kartograph.js/) que nos permiten trabajar con mapas. Podríamos seguir nombrando ejemplos, pero es difícil acotar un listado justo, porque las posibilidades son muchas: https://www.javascripting.com/ 

- Los *frameworks* son *libraries* que tienen por objetivo facilitar la creación de aplicaciones complejas, ofreciendo opciones para construirlas de forma más previsible y homogénea, lo que favorece su crecimiento iterativo e incremental. Ejemplos de *framework* son [react.js](https://reactjs.org/) y [vue.js](https://v3.vuejs.org/). 

Para complementar esta introducción, conviene echarle un vistazo a: 

- [¿Cómo agregas JavaScript a tu página?](https://developer.mozilla.org/es/docs/Learn/JavaScript/First_steps/What_is_JavaScript#%C2%BFc%C3%B3mo_agregas_javascript_a_tu_p%C3%A1gina)

- [JavaScript para Gatos](https://jsparagatos.com/)