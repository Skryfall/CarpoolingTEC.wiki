# Bugs y problemas encontrados
## Diferencia entre las resoluciones.
Debido a la diferencia entre nuestros telefonos las resoluciones variaban y ajustar la aplicacion fue complicado
## Rutas
El programa retornaba rutas nulas o no existentes entre dos puntos, debido a que las triangulaba mal
## Clase linea
Android estudio no tenia una clase linea como tal por lo tanto se tuo que crear una para la union entre los puntos
## Configuracion del server
La configuracion con el server deconfiguro IntelliJ muchas veces
## Coneccion entre server y telefono
Se tuvieron muchos problemas a la hora de conectar el telefono al server, hasta que se descubrio que se debia usar un Thread
## Threads
Como los Threads hacian returns nulos, se tuvo que usar callables