Una universidad tecnológica ha decidido implementar un sistema para contribuir con la solución del problema
de disponibilidad de espacios de parqueo en su sede central. Para esto ha iniciado un proyecto que consiste
en una aplicación mobile que tiene por fin motivar el Carpooling entre sus estudiantes y disminuir la cantidad
de vehículos en el recinto.

Esta aplicación debe permitir que los estudiantes que cuentan con un vehículo para trasladarse a la sede
central indiquen si cuentan con espacios disponibles y que los alumnos que requieren transporte registren su
requerimiento. Con base en esta información, el sistema seleccionar dos opciones: 1) la aplicación determina
cuales estudiantes estarán en la ruta para que el estudiante-conductor los pueda recoger o 2) el conductor
selecciona los pasajeros que trasladará con base en la información que tiene registrada. El sistema calcula la
mejor ruta para pasar por los estudiantes y llegar al recinto académico.

Como parte del proyecto la universidad ha solicitado la implementación de un prototipo que simule el
funcionamiento de la aplicación. Lo anterior tiene por fin validar con los estudiantes aspectos de usabilidad de
la versión final del producto.

Este prototipo estará compuesto por los siguientes elementos:

➔ StudentApp: Aplicación mobile para uso de los estudiantes sin vehículo.

➔ DriverApp: Aplicación mobile que usan los estudiantes que tienen vehículos.

➔ CarpoolingServer: Encargado de gestionar toda la lógica del sistema.

La comunicación entre los elementos anteriores debe ser utilizando archivos JSON y toda información que sea
almacenada debe ser utilizando archivos XML.