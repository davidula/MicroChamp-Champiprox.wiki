**MICROCHAMP**


**Descripción del problema**
Tenemos que abordar la automatización de un cuarto de crecimiento de champiñones.
Básicamente debemos controlar dos parámetros ambiente: temperatura y humedad.
En base a esos dos parámetros, se establecerá mediante software la gestión de la activación de dos salidas a las que se conectarán dos relés (funcionamiento binario) que actuarán sobre los respectivos mecanismos de incremento de humedad ambiente (pulverizador de agua) y descenso de temperatura ambiente (conector de extractor de ventilación).
Adicionalmente, el cliente nos pide poder activar un hilo musical para un mejor desarrollo de la producción que se active cada cierto tiempo durante cierto tiempo.

**Programa: Diagrama de flujo**
![](https://scontent-mia3-2.xx.fbcdn.net/v/t1.0-9/30728550_952479221586166_5820794306675343360_n.jpg?_nc_cat=0&oh=bc9b242beaf276368195cb4367fcb1a4&oe=5B62D263)


**Requisitos de Microprocesador**
En base a la descripción del problema, requeriremos de dos registros como entrada externa (T_in para Temperatura y H_in para Humedad), tres registros binarios de salidas (Act_T, Act_H, Act_P), dos registros programables para la comparación con los valores requeridos (T_max y H_min) y otros dtres para la programación del activador por tiempo (Reloj, P_on y P_off).
El equipo acuerda estudiar la posibilidad de la amplicación del hardware en función del coste para que el micro pueda ser empleado en proyectos algo más complejos sin coste adicional (una vez determinados los componentes a utilizar, aprovechar su capacidad al máximo en el diseño, por ejemplo, añadiendo registros adicionales en función de la memoria o salidas y entradas adicionales, aunque en este caso queden sin utilizar.

**Repertorio de instrucciones**
Para la operatividad requerida, será necesaria la suma, la resta, la comparación, la lectura y la escritura de registros.

* **STORE** REG NUM	Almacena en el registro %1 el número %2
* **LOAD** REG	Carga el valor del registro %1 en la pila
* **NEG** REG	Carga el valor en negativo del registro %1 en la pila
* **CMP**	Compara los dos últimos elementos de la pila y salta a JUMP 	si el segundo obtenido de la misma no es mayor
* **SUM** REG	Suma los dos últimos elementos de la pila en el registro %1
* **JUMP**	Recibe el salto de CMP para realizarlo si se cumple

**Programa**
Este es el programa en ensamblador:

//Inicializa
STORE Act_H 0
STORE Act_T 0
STORE Act_P 0
STORE Reloj 0

//Hora
SUM Reloj Clock Reloj
CMP Act_P 0
JNZ 7 // Si Act_P no es mayor que 0 se salta 7 lineas (PC+7)  Asegurar que JNZ salta si no se da lo anterior INVESTIGAR
CMP Reloj H_Off
JNZ 9 // Al final de Hora
STORE Act_P 1
STORE Reloj 0
JMP 5 // Salta 5 lineas para evitar el caso descartado en la comparación
CMP Reloj H_On // Viene del primer JNZ
JNZ 3 // Al final de Hora
STORE Act_P 0
STORE Reloj 0

//Temperatura
CMP T_in T_max
JNZ 2
STORE Act_T 1
JMP 2
STORE Act_T 0

//Humedad
CMP H_min H_in
JNZ 3
STORE Act_H 1
JMP 2 // -> Asegurar que esto vuelve al inicio del progama porque esa linea no existe INVESTIGAR
STORE Act_H 0





