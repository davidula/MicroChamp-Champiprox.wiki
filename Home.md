



**PRIMERA TAREA:**

**RISC**

**Descripción del problema**
Tenemos que abordar la automatización de un cuarto de crecimiento de champiñones.
Básicamente debemos controlar dos parámetros ambiente: temperatura y humedad.
En base a esos dos parámetros, se establecerá mediante software la gestión de la activación de dos salidas a las que se conectarán dos relés (funcionamiento binario) que actuarán sobre los respectivos mecanismos de incremento de humedad ambiente (pulverizador de agua) y descenso de temperatura ambiente (conector de extractor de ventilación).
Adicionalmente, el cliente nos pide poder activar un hilo musical para un mejor desarrollo de la producción que se active cada cierto tiempo durante cierto tiempo.

**Programa: Diagrama de flujo**
![](https://www.facebook.com/photo.php?fbid=952479214919500&set=a.122057467961683.25922.100004722908116&type=3)


**Requisitos**
En base a la descripción del problema, requeriremos de dos registros como entrada externa, dos registros binarios de salida, y dos registros programables para la comparación con los valores requeridos. Así mismo, para dicha comparación se requerirán dos registros más con la finalidad de almacenar cálculos, y una pila.

**Repertorio de instrucciones**
Para la operatividad requerida, será necesaria la suma, la resta, la comparación, la lectura y la escritura de registros.

* **STORE** REG NUM	Almacena en el registro %1 el número %2
* **LOAD** REG	Carga el valor del registro %1 en la pila
* **NEG** REG	Carga el valor en negativo del registro %1 en la pila
* **CMP**	Compara los dos últimos elementos de la pila y salta a JUMP 	si el segundo obtenido de la misma no es mayor
* **SUM** REG	Suma los dos últimos elementos de la pila en el registro %1
* **JUMP**	Recibe el salto de CMP para realizarlo si se cumple
