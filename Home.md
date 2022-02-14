# Welcome to the sc202210u1e1-Joelstep wiki!
## CODIGO EN LENGUAJE ENSAMBLADOR
#Ejercicio 1 y 2 completos para el parcial, sigo con la explicación:



(START)
	@24576 #Verificar si se oprimio una tecla
	D=M
	@0
	D;JEQ
	@67   #Verificar si se oprimio la F o la C
	D=D-A
	@31
	D;JLE
	@8196 #Inicio para el relleno de la pantalla
	MD=A
	@21
	M=D
	@16380
	D=A
	@20
	M=D
	@20
	A=M
	M=-1
	@20
	D=M
	@1
	D=D+A
	@20
	M=D
	@21
	MD=M-1
	@16   #Si llegó a cero(osea no hay mas para rellenar) vuelve al inicio, esperando la tecla
	D;JGT
	@0
	D;JLE
	@20  #Inicio para borrar la pantalla
	D=M
	@16380
	D=D-A
	@0
	D;JLE
	@20
	D=M
	@1
	D=D-A
        @0  
        D;JLE
        A=D
	M=0
	@20
	D=M
	@1
	D=D-A
	@20
	M=D
	@31   #Verificar que se vacio al completo
	D;JMP
	0;JMP

##Tanto el challenge 1 y el 2 propuestos están completados, junto a esta sustentación, en donde explico donde suceden las partes clave, muchas graciasss y feliz tarde.