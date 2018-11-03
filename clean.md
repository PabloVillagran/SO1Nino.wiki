# clean
Es una función de tipo void que como requerimiento requiere un char * t por el cual va ir asignando cuando no sea 0, el valor de 0.

Definición de clear

`void *clean(char * t)`

Asignación de funciones de clear

`void *clean(char * t){`

    `int i = 0;//inicializar i`

    `while(t[i]!=0){//cuando no sea 0 el arreglo t posición i sera 0.`

        `t[i] = 0;`

        `t++;`

    `}`

`}`