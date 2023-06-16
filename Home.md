# Evidencia Final

***

## Acerca de:

Sistema de registro de doctores, pacientes y citas médicas.

***

## Proyecto: 

Función **registrarDoctor**(id, Nombre, Especialidad, i): Esta función se utiliza para registrar a un doctor en el sistema. Toma los siguientes parámetros:
* id
* Nombre
* Especialidad
Esta función solicita al usuario que ingrese el ID, nombre y especialidad del doctor.

***

Función **registrarPaciente**(id, Nombre, i): Esta función se utiliza para registrar a un paciente en el sistema. Toma los siguientes parámetros:

* id
* Nombre

Esta función solicita al usuario que ingrese el ID y nombre del paciente, y los guarda en sus listas.

***

Función **crearCita**(idCita, Fecha, Hora, Motivo, idDoctor, idPaciente, i): Esta función se utiliza para crear una cita médica entre un doctor y un paciente. Toma los siguientes parámetros:

* idCita
* Fecha
* Hora
* Motivo 
* idDoctor
* idPaciente

Esta función solicita al usuario que ingrese el ID, fecha, hora, motivo, ID del doctor y ID del paciente relacionados con la cita, y los guarda en las listas correspondientes.

***

Función **mostrarUsuarios**(idDoctores, NombreDoctores, EspecialidadDoctores, idPacientes, NombrePacientes, idCitas, FechaCitas, HoraCitas, MotivoCitas, idDoctorCitas, idPacienteCitas, numDoctores, numPacientes, numCitas): Esta función se utiliza para mostrar los registros existentes de doctores, pacientes y citas. Toma los siguientes parámetros:

* idDoctores
* NombreDoctores
* EspecialidadDoctores
* idPacientes
* NombrePacientes
* idCitas
* FechaCitas
* HoraCitas
* MotivoCitas
* idDoctorCitas
* idPacienteCitas
* numDoctores
* numPacientes
* numCita

Esta función final es la que llama a todos los datos anterior y abre un menu interactivo con el que muestra lo que le solicites
