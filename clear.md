# clear
Es una función generada en c para realización de la limpieza de la pantalla del sistema operativo, entre sus principales características por lo que reescribirá en la pantalla vacía, por lo que se declara vacía

Declaración de primera de funcion void clear

/*limpia la pantalla del monitor de la computadora*/

`void clear();`

Declaración de la asignación de funcion void clear

`void clear(){//declaración de la limpieza de la pantalla`
 
`unsigned int j = 0;// asignación de el eje j`

 `/*Limpia la pantalla*/`

 `while(j < 80 * 25 * 2) {// realización de un ciclo en donde j tiene que ser mayor que las dimensionales 80* 25 *2`

  `vm[j] = ' '; //definición escritura`

  `vm[j+1] = 0x07;`

  `j = j + 2;// sumatoria de j con el valor de j + 2`

 `}`

`}`