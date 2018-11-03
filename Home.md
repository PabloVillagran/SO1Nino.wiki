# Welcome to the **KNino** wiki!
**KNino** es un kernel simple hecho en C que contiene operaciones básicas de una calculadora. La interacción con el sistema operativo es por medio de una consola con los siguientes comandos:
*  sum
*  prod
*  div
*  pow
*  playdead
*  die
*  bark

## Restircciones:
* KNino cuenta con reconocimiento parcial del teclado y solo reconoce los caracteres que serán útiles para la ejecución de sus funciones. 
* Aunque no se ha probado, la función _bark_ debe reproducir un sonido (*beep*) en el hardware físico. En una máquina virtual el controlador de sonido no está al alcance del kernel.
* Las instrucciones para apagar el equipo avisan a la máquina virtual que debe haber una desconcección del hardware, sin embargo VirtualBox no lo reconoce como un apagado completo del sistema y reinicia su ejecución.

## Funciones del kernel:
boot.asm
1. start
2. reboot
3. shutdown_success

boot.c
*  kmain
* clear
* draw
* print
* debugKeyPress
* atoi
* itoa
* printc
* charByCode
* cursor
* backSpace
* concat
* strlen
* funBegins
* equals
* sumar
* multi
* divin
* powe
* memset
* clean
