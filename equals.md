# equals
Es una funcion que retorna numero entero que compara una cadena de char y con otra y verifica si son iguales

Definicion de funcion de retorno numerico enteron equals

`void equals (char * a, char * b)`

Asignacion de funciones de funcion equals

`int equals(char * a, char * b){`

 `unsigned int la = strlen(a);//realiza un conteo de a y b`

 `unsigned int lb = strlen(b);`

 `if(la != lb){ return 0;// compara si a no es igual que b`

 `}else{//de otro modo retorna la con cero y cuando no halla \0 va retornar 0 y empeza a sumarlo la`

  `la = 0;`

  `while(a[la]!='\0'){`

   `if(a[la]!=b[la]) return 0;`

   `la++;`

  `}`

 `}`

 `return 1;//retorna uno`

`}`