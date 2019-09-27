# Bugs sin solucionar del programa
* Las compuertas se pueden arrastrar encima de los botones y de la paleta y no están limitadas en el pane.
* Si se arrastra una compuerta fuera de la pantalla, no hay forma de recuperarla o eliminarla.
* El programa dura mucho cargando una tabla que tenga muchas entradas.
* Al crear una tabla el circuito queda con los últimos valores que la tabla le asignó entonces hay que restablecerlo
 
## Problemas que surgieron en el desarrollo del proyecto

**En el diseño de circuitos**

* Errores de null pointer cuando se estaba empezando a hacer pruebas y funciones de listas. (Arreglado)
* La compuerta NOT por ser la única que tiene una sola entrada estaba fallando al hacer la operación porque se necesitaba conectar más de una entrada (Arreglado)



**En la simulación de circuitos**

* Al hacer la función de simulación había que hacerlo en orden para que se actualizaran bien los valores de cada compuerta. (Arreglado)
* La tabla de verdad no se rellenaba por fila si no por columna y las listas observable las estaba acomodando mal (Arreglado).
* 


**En la interfaz de usuario**

* El controller de Scene Builder no estaba funcionando y no mostraba ninguna ventana. (Arreglado)
* Al arrastrar las compuertas se podían salir de la pantalla (Sin arreglar)
* Las líneas que simulaban las conexiones se dibujaban en un lugar diferente al que yo le decía con el mouse (Arreglado)
* Cuando se conectaba una compuerta con otra si se borraba una de las compuertas, al tratar de borrar el cable de conexión daba error porque no encontraba a la compuerta ligada con esa conexión (Arreglado).

