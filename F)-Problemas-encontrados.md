# Bugs sin solucionar del programa
* Las compuertas se pueden arrastrar encima de los botones y de la paleta y no están limitadas en el pane.
* Si se arrastra una compuerta fuera de la pantalla, no hay forma de recuperarla o eliminarla.
* El programa dura mucho cargando una tabla que tenga muchas entradas.
* Al crear una tabla el circuito queda con los últimos valores que la tabla le asignó entonces hay que restablecerlo.
* Hacer retroalimentación entre compuertas genera problemas
 
## Problemas que surgieron en el desarrollo del proyecto

**En el diseño de circuitos**

* Errores de null pointer cuando se estaba empezando a hacer pruebas y funciones de listas. (Arreglado)
* La compuerta NOT por ser la única que tiene una sola entrada estaba fallando al hacer la operación porque se necesitaba conectar más de una entrada (Arreglado)
* Cuando se diseña un circuito que involucra feedback no genera los resultados esperados. (Sin arreglar)


**En la simulación de circuitos**

* Al hacer la función de simulación había que hacerlo en orden para que se actualizaran bien los valores de cada compuerta. (Arreglado)
* La tabla de verdad no se rellenaba por fila si no por columna y las listas observable las estaba acomodando mal.(Arreglado)
* La función de simular circuito no funcionaba para guardar los valores de salida dependiendo de la entrada para ponerlos en la tabla.(Arreglado)


**En la interfaz de usuario**

* El controller de Scene Builder no estaba funcionando y no mostraba ninguna ventana. (Arreglado)
* Cuando se ponían imágenes desde Scene Builder al correrlo en Java no aparecían. (Arreglado)
* El drag and drop estaba dando problemas cuando uno le daba click a la compuerta y la arrastraba, aparecía en un lugar diferente al mouse. (Arreglado)
* Al arrastrarlas las compuertas se pueden salir de la pantalla. (Sin arreglar)
* Las líneas que simulaban las conexiones se dibujaban en una posición diferente al que se le asignaba con el mouse.(Arreglado)
* Cuando se conectaba una compuerta con otra si se borraba una de las compuertas, al tratar de borrar el cable de conexión daba error porque no encontraba a la compuerta ligada con esa conexión. (Arreglado)

