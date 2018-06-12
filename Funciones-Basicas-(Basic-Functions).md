### -Funciones Básicas

***
La librería -SSM- contiene una serie de funciones disponibles para la manipulacion de puntuaciones.
El modulo a utilizar esta compuesto por un espacio para nombre (3 inciales) y puntuación.

#### 1. Inicialización de una tabla:
`Scoreboard* miTabla = new Scoreboard;`

De esta forma se una tabla de posiciones que estará lista para su uso.

#### 2. Insertar Puntuacion:
`miTabla->insertScr(char nombre[3], int puntuacion);`

Para insertar una puntuación a la tabla se deberá ingresar un array de 3 char con las iniciales a almacenar y un int de puntuación.

#### 3. Ordenar Tabla:
La tabla se ordena de mayor a menor automáticamente al insertar una puntuación, sin embargo, esta función esta disponible para cualquier necesidad.

`miTabla->sortScr();`

#### 4. Leer la Tabla:
Para obtener los datos de la tabla es necesario crear un Nodo primero:

`Nodo _nodo;`

Luego aqui se almacenarán los datos de una posición en especifico solicitada por el usuario:

`_nodo= miTabla->showScr(int posicion);`

De esta forma podremos obtener los valores de una posición que podrán ser accedidos como `_nodo.name` y `_nodo.score`. La tabla original no se verá modificada por esta función.

#### 5. Limpiar la lista:
`miLista->resetScr();`

Esta función reinicia todos los valores de la tabla a los valores por defecto ("AAA" 0000000).

***
A partir de estas funciones usted es libre de utilizarla a su gusto y necesidad.


***

### -Basic Functions

***
The -SSM- library contains a series of functions available for the manipulation of scores.
The module to use is composed of a space for name (3 initials) and punctuation.

#### 1. Initialization of a table:
`Scoreboard * myTable = new Scoreboard;`

In this way you can create a table of positions that will be ready for use.

#### 2. Insert Punctuation:
`myTable->insertScr(char name [3], int punctuation);`

To insert a score into the table, you must enter an array of 3 char with the initials to store and an int of score.

#### 3. Sort Table:
The table is sorted automatically from highest to lowest when a new score is inserted, however, this function is available for any need.

`myTable->sortScr();`

#### 4. Read the Table:
To obtain the data from the table it is necessary to create a Node first:

`Nodo _node;`

Then here the data of a specific position requested by the user will be stored:

`_node = myTable->showScr(int position);`

In this way you can obtain the values ​​of a position that can be accessed as `_nodo.name` and` _nodo.score`. The original table will not be modified by this function.

#### 5. Clean the list:
`myList-> resetScr ();`

This function resets all values ​​in the table to the default values ​​("AAA" 0000000).

***
From these functions you are free to use it to your liking and need.
