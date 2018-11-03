# atoi (Ascii to Int)
Es la función encargada de transformar cualquier cadena de caracteres válida en un numero entero. Si el ingreso no es un número la función retornará valores no esperados.

Declaración de función 

`log atoi(char * c)`

Asignación de la función atoi y su retorno

`long atoi(char * c){`

    `unsigned long l = strlen(c);//asignamiento de long`

    `long result = 0;`

    `long i = 0;`


    `int boo = 0;`

    `//for(int i=0; i<l; i++){//comienza el ciclo en búsqueda de valores como enter y valores negativos`

    `while(c[i]!='\0'){`

        `if(c[i]=='-')boo=1;`

        `else result = result * 10 + ( c[i] - '0' );`

        `i++;`

    `}`

    `if(boo){`

     `result = result * -1;//conversión a numero positivo`

    `}`

    `return result;`

`}`
