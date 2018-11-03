# shutdow_success
Es el declaracion de una funcion llamada shutdow_success generada en el proyecto que ejecuta un comando para causar el apagado del ordenador por lo que genera transferencias de datos del sistema causando el apagado del ordenador como resultado. Por lo que mas adelante se utilizara este comando en el proyecto de c para causar el apagado en el sistema operativo.

Esta función es llamada al finalizar la ejecución del ciclo infinito de KMain

;declaracion de la funcionalidad de shutdown_sucess
`global start`

`global reboot`

`global shutdown_success`

;declaración de la funcionalidad que permite el apagado de la computadora

	`mov ax, 0x1000`
	`mov ax, ss-`
	`mov sp, 0xf000`
	`mov ax, 0x5307`
	`mov bx, 0x0001`
	`mov cx, 0x0003`
	`int 0x15`
