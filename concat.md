# concat
Es una función de void que tiene como propósito asignar los elementos de s2 a s1, con la condición de que j no puede '\0' y designa ultimo un colocar en s1 : '\0'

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