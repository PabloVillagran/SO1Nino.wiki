# clean
Es una función de tipo void su función es limpiar la pantalla

Definición de clear

`void *clean(char * t)`

Asignación de funciones de clear

`void *clean(char * t){`

    `int i = 0;//inicializar i`

    `while(t[i]!=0){//empieza a limpiar la pantalla

        `t[i] = 0;`

        `t++;`

    `}`

`}`