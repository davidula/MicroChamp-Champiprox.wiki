**MICROCHAMP**



**Descripción del problema**
Tenemos que abordar la automatización de un cuarto de crecimiento de champiñones.
Básicamente debemos controlar dos parámetros ambiente: temperatura y humedad.
En base a esos dos parámetros, se establecerá mediante software la gestión de la activación de dos salidas a las que se conectarán dos relés (funcionamiento binario) que actuarán sobre los respectivos mecanismos de incremento de humedad ambiente (pulverizador de agua) y descenso de temperatura ambiente (conector de extractor de ventilación).
Adicionalmente, el cliente nos pide poder activar un hilo musical para un mejor desarrollo de la producción que se active cada cierto tiempo durante cierto tiempo.

**Programa: Diagrama de flujo**
![](https://scontent-mia3-2.xx.fbcdn.net/v/t1.0-9/30728550_952479221586166_5820794306675343360_n.jpg?_nc_cat=0&oh=bc9b242beaf276368195cb4367fcb1a4&oe=5B62D263)


**Requisitos de Microprocesador**
En base a la descripción del problema, requeriremos de dos registros como entrada externa (T_in para Temperatura y H_in para Humedad), tres registros binarios de salidas (Act_T, Act_H, Act_P), dos registros programables para la comparación con los valores requeridos (T_max y H_min) y otros dos para la programación del activador por tiempo (P_on y P_off).
El equipo acuerda estudiar la posibilidad de la amplicación del hardware en función del coste para que el micro pueda ser empleado en proyectos algo más complejos sin coste adicional (una vez determinados los componentes a utilizar, aprovechar su capacidad al máximo en el diseño, por ejemplo, añadiendo registros adicionales en función de la memoria o salidas y entradas adicionales, aunque en este caso queden sin utilizar.

**Repertorio de instrucciones**
Para la operatividad requerida, será necesaria la suma, la resta, la comparación, la lectura y la escritura de registros.

* **STORE** REG NUM	Almacena en el registro %1 el número %2
* **LOAD** REG	Carga el valor del registro %1 en la pila
* **NEG** REG	Carga el valor en negativo del registro %1 en la pila
* **CMP**	Compara los dos últimos elementos de la pila y salta a JUMP 	si el segundo obtenido de la misma no es mayor
* **SUM** REG	Suma los dos últimos elementos de la pila en el registro %1
* **JUMP**	Recibe el salto de CMP para realizarlo si se cumple
