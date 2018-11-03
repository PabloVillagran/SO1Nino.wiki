print
Es la función que declara la escritura en la pantalla sin la utilización de un enter lo cual se tiene su utilización en varios procesos como draw como principal propósito es la escritura del texto

Se comienza declarando la funcion void print

`void print()`

Después se comienza la asignación de la función de imprimir

`void print(char *str){//declaración de la función void print`
 
`unsigned int j = 0;//inicialización de eje j`
 
`while(str[j] != '\0') {//realiza un ciclo con la excepción de que no puede tener enter`
 
  `printc(str[j], position);//otro modo inicializa una escritura con fin de linea`
 
  `position++;//sumatoria de las variables posición y eje j`
 
  `++j;`
 
`}`

`}`