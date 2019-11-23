## Estructuras utilizadas 

Para este proyecto se utiliza un grafo como estructura de datos para la manipulación de nodos y aristas. El grafo tiene un único número asignado para poder identificarse, también tiene un array de objetos tipo nodo y tipo arista.

**Estructura del nodo:**
* id:número para identificar el grafo
* inDegree: grado entrante
* outDegree: grado saliente
* entity: objeto JSON que obtiene el dato de la entidad almacenada

**Estructura de la arista:**
* id:número asignado a la arista
* start: id del nodo inicial.
* end: id del nodo final.
* weight: peso de la arista.

