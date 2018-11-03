# Welcome to the **KNino** wiki!
**KNino** es un kernel simple hecho en C que contiene operaciones básicas de una calculadora. La interacción con el sistema operativo es por medio de una consola con los siguientes comandos:
*  [sum](https://github.com/PabloVillagran/SO1Nino/wiki/sum)
*  [prod](https://github.com/PabloVillagran/SO1Nino/wiki/prod)
*  [div](https://github.com/PabloVillagran/SO1Nino/wiki/div)
*  [pow](https://github.com/PabloVillagran/SO1Nino/wiki/pow)
*  [playdead](https://github.com/PabloVillagran/SO1Nino/wiki/playdead)
*  [die](https://github.com/PabloVillagran/SO1Nino/wiki/die)
*  [bark](https://github.com/PabloVillagran/SO1Nino/wiki/bark)

## Restircciones:
* KNino cuenta con reconocimiento parcial del teclado y solo reconoce los caracteres que serán útiles para la ejecución de sus funciones. 
* Aunque no se ha probado, la función _bark_ debe reproducir un sonido (*beep*) en el hardware físico. En una máquina virtual el controlador de sonido no está al alcance del kernel.
* Las instrucciones para apagar el equipo avisan a la máquina virtual que debe haber una desconcección del hardware, sin embargo VirtualBox no lo reconoce como un apagado completo del sistema y reinicia su ejecución.
* La consola solo es capaz de reconocer 3 tokens separados por espacio para cada comando. Esto significa que si se desea programar una función que requiera de más parámetros se deberá alterar la función _funBegins_.

## Funciones del kernel:
boot.asm
1. [start](https://github.com/PabloVillagran/SO1Nino/wiki/Start)
2. [reboot](https://github.com/PabloVillagran/SO1Nino/wiki/reboot)
3. [shutdown_success](https://github.com/PabloVillagran/SO1Nino/wiki/shutdow_success)

boot.c
*  [kmain](https://github.com/PabloVillagran/SO1Nino/wiki/kmain)
* [clear](https://github.com/PabloVillagran/SO1Nino/wiki/clear)
* [draw](https://github.com/PabloVillagran/SO1Nino/wiki/draw)
* [print](https://github.com/PabloVillagran/SO1Nino/wiki/print)
* [debugKeyPress](https://github.com/PabloVillagran/SO1Nino/wiki/debugKeyPress)
* [atoi](https://github.com/PabloVillagran/SO1Nino/wiki/atoi)
* [itoa](https://github.com/PabloVillagran/SO1Nino/wiki/itoa)
* [printc](https://github.com/PabloVillagran/SO1Nino/wiki/printc)
* [charByCode](https://github.com/PabloVillagran/SO1Nino/wiki/charByCode)
* [cursor](https://github.com/PabloVillagran/SO1Nino/wiki/cursor)
* [backSpace](https://github.com/PabloVillagran/SO1Nino/wiki/backSpace)
* [concat](https://github.com/PabloVillagran/SO1Nino/wiki/concat)
* [strlen](https://github.com/PabloVillagran/SO1Nino/wiki/strlen)
* [funBegins](https://github.com/PabloVillagran/SO1Nino/wiki/funBegins)
* [equals](https://github.com/PabloVillagran/SO1Nino/wiki/equals)
* [sumar](https://github.com/PabloVillagran/SO1Nino/wiki/sumar)
* [multi](https://github.com/PabloVillagran/SO1Nino/wiki/multi)
* [divin](https://github.com/PabloVillagran/SO1Nino/wiki/divin)
* [powe](https://github.com/PabloVillagran/SO1Nino/wiki/powe)
* [memset](https://github.com/PabloVillagran/SO1Nino/wiki/memset)
* [clean](https://github.com/PabloVillagran/SO1Nino/wiki/clean)
