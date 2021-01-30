## Estructuras en el programa
En Circuit Designer, se utilizó el grafo y el multigrafo, para poder crear los circuitos resistivos. Cada circuito es creado con nodos, fuente y resistencias. Entonces se puede trazar como grafo la forma del circuito que se creó por el usuario.

### Grafos
Un grafo es un conjunto de vértices unidos por aristas, con cada vértice teniendo un dato como un número o una serie de datos. La unión de estos vértices por aristas señala una relación de los componentes presentes en dicha arista. En Circuit Designer se utiliza un grafo para mantener los datos de cada componente y señalarlos en una etiqueta cuando esté en modo simulación. Estos valores se optaron por ser aleatorios, de modo que cada componente, o más específicamente, cada resistencia muestra su voltaje, resistencia e intensidad en ese momento. Normalmente se utiliza un grafo para las resistencias que se encuentren en serie dentro del circuito creado.


### Multigrafos
Un Multigrafo es un grafo cuyos vértices están unidos por más de una arista, mostrando más de una relación entre ellos. En Circuit Designer el multigrafo se utiliza para, nuevamente, mostrar los datos de cada resistencia, con diferencia de que se utiliza más para las resistencias que están en paralelo, puesto que éstas son más complicadas que los circuitos en serie.

