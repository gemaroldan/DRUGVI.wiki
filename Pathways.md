## Visualización de Rutas de Señalización (Pathways)

El visualizador permite explorar rutas de señalización celular a partir de los datos proporcionados por **KEGG PATHWAY**, una base de datos biomédica que recopila información estructurada sobre procesos moleculares en células humanas.

### ¿Qué son las rutas de señalización?

Las **rutas de señalización** representan conjuntos de interacciones moleculares (principalmente entre genes y proteínas) que regulan funciones celulares como la proliferación, apoptosis o respuesta inmune. Son esenciales para comprender procesos fisiológicos y enfermedades.

### Datos utilizados

Para la representación de estas rutas se ha utilizado la base de datos **KEGG PATHWAY**, en concreto:

- Rutas humanas (`hsaXXXXX`) relevantes para señalización y enfermedad.
- Genes/proteínas implicados en cada ruta.
- Relaciones funcionales entre entidades (activación, inhibición, etc.).
- Estructura jerárquica y gráfica.

### Cómo acceder a las rutas

1. Accede al módulo **“Patways”** desde el menú principal del visualizador.
2. Selecciona una ruta del listado desplegable o utiliza el buscador por nombre o ID (`hsaXXXXX`).
3. La ruta será cargada como un grafo interactivo.

![DRUGVI pathways](./images/pathways.png)


### Interacción con la ruta

Una vez cargada la ruta, el usuario puede:

- **Explorar el grafo**.
- **Consultar información detallada** de cada nodo (nombre del gen, función, enlaces externos).
- **Resaltar genes seleccionado** con interacciones farmacológicas conocidas.

## Filters

## Result

### Ejemplo de uso

1. Buscar la ruta **"PI3K-Akt signaling pathway"** (`hsa04151`).
2. Visualizar el grafo y ubicar genes como **AKT1**, **PIK3CA**, **MTOR**.
3. Identificar, mediante colores o iconos, los genes o metabolitos.
4. Selección del nodo efecto muestra todos los caminos desde todos los inicios posibles al nodo seleccionado (nodo final).
5. Selección del inicio del nodo efecto muestra el camino desde el nodo inicial seleccionado al nodo efector seleccionado (nodo final). 


### Notas adicionales

- Las rutas pueden tardar unos segundos en cargarse por la complejidad del grafo.
- Algunos genes pueden estar implicados en múltiples rutas; esta relación puede explorarse desde el nodo correspondiente.
- En el detalle del nodo se incluye información cruzada con bases de datos de fármacos.

---

Este módulo está diseñado para facilitar el análisis funcional y la generación de hipótesis para el descubrimiento y reposicionamiento de fármacos.



[< Previous](./Introducction 'Introducction') | [> Next](./SelectedNode 'SelectedNode')