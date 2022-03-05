Welcome to the sc2022-10-u2-e1-ellore23 wiki!

**Resolución del problema**

Explicación getArray:

Para la función de getArray, declaré una variable local size para guardar el dato del tamaño del arreglo que digite el usuario,sin embargo el dato que introducía el usuario tiene dos inconvenientes, el primero es que es en código ASCII y el segundo es que también introduce el caracter enter.
Para arreglar esto, utilice el código que me permite ir al último dato del arreglo guardado y convertir el valor a /0 para solo guardar el código ASCII, posteriormente convertí el valor de ASCII que a entero y poder guardarlo correctamente en la variable size de la estructura dada por el programa.
Con el dato del entero en la variable size, se puede utilizar malloc para guardar el espacio en la memoria del tamaño del arreglo, y después utilizar un for hasta llegar al tamaño final (for(i<size) )leyendo los datos del usuario, convirtiéndolos de ASCII a enteros y después almacenarlos en el arreglo. 

Explicación arrayCommon:

Primero declaré una cadena de condicionales que encontraran el arreglo con el tamaño más grande y después pasaba este tamaño a un arreglo interno y posteriormente al arr3
El arreglo interno tenía un tamaño que a veces no se podía terminar de llenar con los datos compartidos y me enteré por medios externos que C los rellena con datos aleatorios, entonces inicialicé todo el arreglo en -1, para que no fuera leído por el sistema.
Después de tener un tamaño base del arreglo interno, creé un vector que recorriera los datos de los dos arreglos principales y si detectaba que el número del vector 1 se repetía en el vector 2 entra a un ciclo que con ayuda de una variable, mientras que no se pasen del tamaño preestablecido por el arreglo interno y no se repita, coloca los datos en el mismo arreglo interno.

Con el arreglo interior completo, procedo a guardar un espacio en la memoria para el tercer arreglo, y por último, con la ayuda de otro ciclo for, paso los datos del arreglo interno al 3er arreglo.

