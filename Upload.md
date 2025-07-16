## CLI (Comman Line Interface)

### Util
~~~
# Show help
$ python cli/main.py --help
~~~


### Pathways
Comandos para realizar la carga de caminos de señalización.
~~~
# Load default pathways
$ python cli/main.py load-pathway
~~~

~~~
# Load pathways only select pathway
$ python cli/main.py load-pathway --pathways hsa04210,hsa04152
~~~

~~~
# Load pathways select files pathways
$ python cli/main.py load pathway \
  --pathways hsa04210 \
  --nodes hsa04210_nodes.tsv \
  --relations hsa04210_relations.tsv \
  --metadata hsa04210_metadata.tsv
~~~

### Ciruits
Comandos para realizar la subida a la Base de datos de los circuitos.

~~~
# Load default circuits
$ python cli/main.py load-circuit
~~~

~~~
# Load only circuits selected
$ python cli/main.py load-circuit --diseases FamiMela
~~~

~~~
# Load pathways select files 
~~~