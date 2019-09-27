### Principales algoritmos desarrollados:

**En la clase Compuerta:**
Es la clase padre, sus clases hijas son los tipos de compuertas que el programa tiene en su paleta y a partir de ellas se crean las compuertas.

Todas las clases hijas de Compuerta tienen una lista con sus InputGates, una con sus OutputGates, un label, un id y un valor asociado. Para poder calcular el valor de la compuerta se sobreescribe en cada clase hija un método operacion() que lo que hace es llamar al método searchAmount(boolean x) que busca la cantidad de true o false que tiene en sus InputGates y devuelve un entero con la cantidad que encontró. Por ejemplo para una compuerta AND el método operación va a preguntar si tiene algún 0 en sus entradas y si la respuesta es que si entonces le asigna a su atributo valor = false. En el caso de una XOR pregunta si la cantidad de 1s que hay es impar y si lo es le asigna true al valor. En código es `this.valor = (searchAmount(true)%2 != 0);`. Y así va haciendo la operación dependiendo de la compuerta. También existe a compuerta entrada que su método operación es asignar el valor que ya tenía predefinido y además tiene el método change() que le pasa el valor a true si estaba en false y viceversa y el método setToTrue() que la pone en verdadero y setToFalse() que la pone en falso.

**En la clase Circuito**



