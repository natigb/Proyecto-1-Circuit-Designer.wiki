# Estructura de datos utilizada:

***

## Listas Enlazadas (Clase LinkedList)

Es la principal estructura de datos que se encuentra en el proyecto. Las listas enlazadas se utilizaron porque son estructuras de datos dinámicas y a la hora de crear un circuito en la aplicación se necesita una estructura en la cual no sea necesario predefinir la cantidad de compuertas que va a tener el circuito para poder agregar las que se necesiten conforme se vaya diseñando.

### Utiliza Nodos (Clase Node)

La clase Node contiene un atributo Object con lo que se quiere guardar en el mismo y un atributo apuntando al nodo siguiente. Y de métodos tiene sus respectivos getters y setters.

### Atributos y métodos

Tiene como atributos un Node head que es el apuntador al inicio de la lista y empieza apuntando a null y un int size que guarda  la cantidad de elementos que tiene la lista.

Tiene métodos como: 
* clearList(): Borra toda la lista
* deleteByIndex(): Borra el elemento en el índice seleccionado
* deleteFirst(): Borra el primer elemento de la lista
* insertFirst(): Inserta un elemento al inicio de la lista
* insertLast(): Inserta un elemento al final de la lista
* isEmpty(): Retorna true/false si la lista está vacía
* printList(): Imprime la lista en consola
* searchByIndex(): Devuelve el nodo que se encuentra en el índice seleccionado

 


