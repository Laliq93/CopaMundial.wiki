=='''Modulo 1.4: Gestión de Equipos.'''==

==='''CU_M5_01: Crear Equipo'''===
{| 
!Caso de uso
|Crear Equipo
|- 
!Código
|CU_M4_01
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. Existencia de cuenta administrador en el sistema.
*2. Administrador logueado en el sistema
*3. El equipo no exista.
|-
!Condición Final del Éxito
|Administrador crea el equipo en el sistema
|-
!Condición Final de Fallo
|Administrador crea el equipo en el sistema
|-
!Actor Primario
|Usuario Administrador
|-
!Disparador
|Presionar Botón “Crear Equipo”
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1.	El administrador presiona el botón “Crear equipo”.
*2.	El sistema muestra la ventana encargada de la creación de equipo.
*3.	El administrador introduce los datos del equipo y presiona guardar.
*4.	El sistema valida que la información introducida sea correcta.
*5.	El sistema valida que no haya un equipo con el mismo nombre registrado en el sistema. 
*6.	El sistema procede a guardar la información del equipo.
*7.	El caso de uso termina.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*3.	El administrador presiona el botón “Cancelar”. El caso de uso termina.
*4.	Los datos son incorrectos. El sistema muestra el mensaje “Datos incorrectos. Vuelva a introducir los datos”. Se regresa al paso 3.
*5.	Ya existe un equipo con el mismo nombre registrado en el sistema. El sistema muestra el mensaje “Ya existe un equipo con el mismo nombre de equipo en el sistema”. Se regresa al paso 3.
|-
|-
!colspan="2"|Sub-variaciones
|-
|colspan="2"|

|-
!colspan="2"|
|-
|colspan="2"|

|}

