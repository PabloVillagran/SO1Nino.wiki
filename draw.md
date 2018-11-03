# draw
Es la función declarada la escritura del mensaje a generar dependiendo del inicio de dicha función en el menú llamado kmain

Manda a imprimir los contenidos de la variable output en pantalla. La variable output está declarada como "Wooffer >".

Por lo que primero se comenzó la declaración de la función void draw

`void draw()`

Por otro caso también la asignación de dicha función void

`/*declaración de la función llamada draw que tiene como propósito la escritura del mensaje en c*/`

`void draw(){`

 `unsigned int j = 0;//inicializacion de los ejes j y i`

 `unsigned int i = 0;`

 `/* Escritura de mensaje */`

 `while(output[j] != '\0') {//ciclo de escritura de mensaje segun la designacion de la posicion`

   `printc(output[j], position);`

   `position++;// inicializa la sumatoria de la variable position`

   `++j;//inicializa la sumatoria de la variable j`

 `}`

 `cursor(i);//llama la funcion del cursor`

`}`