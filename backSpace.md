# backSpace
Es la función encargada del comportamiento de la tecla de borrado.

Definición de función backSpace

`void backSpace()`

Asignación de la funcion backSpace

`void backSpace(){`

 `if(position > initPos){//compara sin la posición es mayor que la posición inicial`

 `printc(' ', position);//por lo que escribe con la función printc el espacio en blanco dependiendo la posición que tenga 
`

  `position--;//empieza a restar la posición`

  `printc(' ', position);// imprimir en la pantalla el espacio en blanco y la posición`

 `}`

`}`
