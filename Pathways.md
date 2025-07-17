# Visualización de Rutas de Señalización (Pathways)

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

### Ejemplo de uso

1. Buscar la ruta **"PI3K-Akt signaling pathway"** (`hsa04151`).
2. Visualizar el grafo y ubicar genes como **AKT1**, **PIK3CA**, **MTOR**.
3. Identificar, mediante colores o iconos, los genes o metabolitos.

## Filters

El visualizador incorpora distintos filtros para facilitar el análisis de las rutas cargadas. Estos filtros permiten enfocar la visualización según criterios biológicos o funcionales:

- **Genes efectores**: al cargar una ruta, se aplica por defecto un filtro que muestra únicamente los **nodos efectores**. Estos corresponden a los genes o proteínas situados al final de la cascada de señalización, responsables de ejecutar la respuesta celular. Este filtro resalta los puntos de salida funcional de la ruta, permitiendo al usuario enfocarse en los posibles efectores biológicos o clínicamente relevantes.

- **Inicio de genes efectores**:  este filtro permite visualizar solo los nodos que actúan como punto de entrada hacia los nodos efectores. Representan los elementos upstream clave cuya activación conduce directamente a una respuesta celular determinada.Este filtro se carga únicamente con los genes de entrada correspodiente al gen efector seleccionado.



## Result

### Ejemplo de uso
A partir de la ruta de señalización utiliza, realiza los siguientes pasos:

4. Selección del nodo efecto muestra todos los caminos desde todos los inicios posibles al nodo seleccionado (nodo final).

![DRUGVI pathways_effector_gene](./images/pathways_effector_gene.png)


5. Selección del inicio del nodo efecto muestra el camino desde el nodo inicial seleccionado al nodo efector seleccionado (nodo final). 

![DRUGVI pathways_ini_effector_gene](./images/pathways_ini_effector_gene.png)


# Notas adicionales

- Las rutas pueden tardar unos segundos en cargarse por la complejidad del grafo.
- Algunos genes pueden estar implicados en múltiples rutas; esta relación puede explorarse desde el nodo correspondiente.
- En el detalle del nodo se incluye información cruzada con bases de datos de fármacos.

---

Este módulo está diseñado para facilitar el análisis funcional y la generación de hipótesis para el descubrimiento y reposicionamiento de fármacos.



[< Previous](./Introducction 'Introducction') | [> Next](./SelectedNode 'SelectedNode')