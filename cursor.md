# cursor
Es una función de void que tiene el propósito del funcionamiento del parpadeo de la salida para efecto de escritura

Declaración de la función de retorno null curso

`void cursor(int pos)`

Asignación de funcionamiento de la función cursor

`void cursor(int pos){`

`vm[(position)*2] = 219;`//asignación de la posición en la virtual machine

`vm[(position)*2+1] = BLINK_OUTPUT;`//inserción de efecto de parpadeo al escribir

`}`