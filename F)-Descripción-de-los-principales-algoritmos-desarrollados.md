### Principales algoritmos desarrollados:

**En la clase Compuerta:**
Es la clase padre, sus clases hijas son los tipos de compuertas que el programa tiene en su paleta y a partir de ellas se crean las compuertas.

Todas las clases hijas de Compuerta tienen una lista con sus InputGates, una con sus OutputGates, un label, un id y un valor asociado. Para poder calcular el valor de la compuerta se sobreescribe en cada clase hija un método operacion() que lo que hace es llamar al método searchAmount(boolean x) que busca la cantidad de true o false que tiene en sus InputGates y devuelve un entero con la cantidad que encontró. Por ejemplo para una compuerta AND el método operación va a preguntar si tiene algún 0 en sus entradas y si la respuesta es que si entonces le asigna a su atributo valor = false. En el caso de una XOR pregunta si la cantidad de 1s que hay es impar y si lo es le asigna true al valor. En código es `this.valor = (searchAmount(true)%2 != 0);`. Y así va haciendo la operación dependiendo de la compuerta. También existe a compuerta entrada que su método operación es asignar el valor que ya tenía predefinido y además tiene el método change() que le pasa el valor a true si estaba en false y viceversa y el método setToTrue() que la pone en verdadero y setToFalse() que la pone en falso.

**En la clase Circuito**

La clase a partir de la cual se crea el circuito tiene como atributos una lista circuito con todas las compuertas que van siendo agregadas, un numIds que guarda un entero que es el ID que va asignando a cada compuerta y un numIn que le va asignando un entero negativo a cada entrada para poder diferenciarlas. También una lista outputIds con los IDs de las compuertas que son outputs (lo mismo para inputs) y un método que los retorna y tiene también un atributo que guarda en orden los valores de las salidas. Estos últimos 3 atributos se utilizan para la elaboración de la tabla de la verdad.

Primero tiene los métodos para agregar un elemento, agregarEntrada() si se quería crear una nueva entrada y nevaCompuerta() si se quiere agregar una nueva compuerta que lo que hacer es insertarla en la lista circuito y le asigna un id dependiendo de si e entrada o compuerta, después si se quieren conectar compuertas se necesita el método conectarCompuerta(int idOut, int idIn) lo que hace es que si yo conecto una salida con la entrada de otra compuerta agrga a la compuerta en los InputGates de uno y el los OutputGates de otro y desconectarCompuerta(int idOut, int idIn) hace lo inverso, lo elimina de la lista de Input/OutputGates. Tiene la función updateGates() que es para actualizar el valor de las compuertas cuando se hace algún cambio y la función de simular el circuito lo que hace es buscar cuales compuertas tienen la lista de OutputGates vacío y muestra un cuadro con el valor de las compuertas. 

  



