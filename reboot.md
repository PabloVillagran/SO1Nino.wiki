# Reboot
Esta es la declaración de una función llamada reboot que realizara el reinicio de la maquina por lo que se tiene que declara la respectivo código que permitirá que se vuelva a iniciar. Entre esta función que causa que la computadora se reinicie causado por la transferencia de datos de 8 bit y la salida, por lo que se utilizara en el archivo c para causar el reinicio del sistema operativo.

; declaración de los comando que permitirán el reinicio de la computadora

`mov al, 0xFE`

;declaracion de la funcionalidad reboot

`global start`

`global reboot`

`global shutdown_success`

`out 0x64, al`