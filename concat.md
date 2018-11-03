# concat
El objetivo original de la función es combinar dos cadenas de caracteres en una sola. No se utilizó la función en el sistema y necesita revisión.

Definición de función concat

`concat(char s1[], char s2[])`

Asignación de la funcion void concat

`void concat(char s1[], char s2[]) {`

 `int i, j;//declaración de los dos ejes`

 `i = strlen(s1);//asignación de la i con la función de strlen`

 `for (j = 0; s2[j] != '\0'; i++, j++) {//comienza un ciclo para la asignación de s2 a s1`

  `s1[i] = s2[j];// coloca lo de s2 a s1`

 `}`

 `s1[i] = '\0'; //coloca al final un \0`

`}`