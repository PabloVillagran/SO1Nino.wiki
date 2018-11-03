# powe
Es una función de tipo char * que como requisito pide dos char * el cual uno sera la base y el otro el exponente, realiza una conversión de los char * a tipo numérico entero realiza su debida operación y después retorna como char *

Declaración de función powe

`char * sumar(char * s1, char * s2)`

Asignación de funciones a función powe

`char * powe(char * s1, char * s2){`
 
`long base = atoi(s1);//convierte a long y define la base`
 
`long expo = atoi(s2);//convierte a long y define el exponencial`
 
`long result = 1;//define que el resultado va ser 1`
 
`while(expo!= 0){//si el exponente no es 0`
 
 `result *= base;//realiza una multiplicación de resultado por la base hasta que expo sea 0`
 
 `expo--;`
 
`}`
 
`return itoa(result, "", 10);// por ultimo solo retorna coloca la función itoa el resultado para su conversión a char *.`

`}`