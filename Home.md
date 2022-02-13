# Welcome to the sc202210u1e1-Joelstep wiki!
## CODIGO EN LENGUAJE EMSANBLADOR
#Ejercicio 1 y 2 completos para el parcial, sigo con la explicación:



(START)
	@24576  #Verificar si se esta pulsando una tecla
	D=M
	@16
	D;JEQ
	@68
	D=D-A #Que tecla se esta pulsando
	@28
	D;JLE
	@21  #Inicio de la grafica del cuadrito
	MD=A
	@10
	M=D
	@16384
	D=A
	@20
	M=D
	@20
	A=M
	M=-1
	@20
	D=M
	@32
	D=D+A
	@20
	M=D
	@21
	MD=M-1
	@0
	D;JGT   #Fin de la grafica, y se salta al inicio para comprobar que se esta opriminedo la tecla para borrar o continuar
	@25     #Inicio del borrador de grafica
	M=D
	@20
	D=M
	@32
	A=D-A
	M=0
	@20
	D=M
	@32
	D=D-A
	@20
	M=D
	@16384
	D=M
	@1
	D=D+A  #Comprobacion de si esta en blanco el cuadro, si lo esta se salta para finalizar el programa 
	@52
	D;JGT
	@25
	D=M
	@0
	D;JLE  #si no, entonces vuelve al inicio para continuar graficando
	@52
        0;JMP  #Fin del programa


Tanto el challenge 1 y el 2 propuestos estan completados, junto a esta sustenctacion, en donde explico donde suceden las partes clave, muchas graciasss y feliz tarde.