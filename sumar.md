# sumar
Es una función de tipo char * que como requisito pide dos char *, realiza una conversión de los char a tipo numérico entero  los suma y después retorna como string

Declaración de función sumar

`char * sumar(char * s1, char * s2)`

Asignación de funciones a función de retorno numérico entero sumar

`char * sumar(char * s1, char * s2){`

 `return itoa(atoi(s1) + atoi(s2),"", 10);//realiza una 
conversión de char * a números enteros, los opera y los convierte nuevamente a tipo char *`

`}`