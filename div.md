# div
### div n1 n2

Instrucción que indica a la computadora que debe dividir los números ingresados _n1_, _n2_. Este comando produce 3 diferentes resultados y es incapaz de retornar fracciones debido a las limitaciones del kernel en general.

Si _n1_ es divisible por _n2_ entonces se realizará la operación normalmente.  
`Wooffer > div 10 5`  
`div 10 5`  
`2`

Si _n1_ no retorna un cosciente entero entonces el comando retornará el residuo de la división.
`Wooffer > div 10 7`  
`div 10 5`  
`MOD 3`

Si _n2_ es igual a 0 entonces el comando retornará _DIV/0_ ya que la operación no está definida.
`Wooffer > div 10 0`  
`div 10 5`  
`DIV/0`

***

