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
!colspan="2"|Planificación

|-
|colspan="2"|

|}

==='''CU_M4_02: Mostrar Equipo'''===
{| 
!Caso de uso
|Mostrar Equipo
|- 
!Código
|CU_M4_02
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1.Existencia de cuenta administrador en el sistema.
*2.Usuario registrado en el sistema.
*3.Administrador logueado en el sistema. 
*4.Usuario logueado en el sistema.
*5.Existencia de equipos en el sistema.

|-
!Condición Final del Éxito
|Usuario ve la información del Equipo
|-
!Condición Final de Fallo
|Usuario no ve la información del Equipo
|-
!Actor Primario|
*Usuario
*Administrador
|-
!Disparador
|Presionar Botón “Equipo”
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1.El administrador presiona el botón “Equipo”.
*2.El sistema muestra la ventana encargada de la visualización de equipos por grupo.
*3.El usuario selecciona uno de los equipos.
*4.El sistema muestra la ventana encargada de la visualización de información de equipo.
*5.El caso de uso termina.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*2. No hay equipos registrados en el sistema. El sistema muestra ventana de Empty State. El caso de uso termina.
|-
|-
!colspan="2"|Sub-variaciones
|-
|colspan="2"|

|-
!colspan="2"|Planificación

|-
|colspan="2"|

|}

==='''CU_M5_03: Modificar Equipo'''===
{| 
!Caso de uso
|Modificar Equipo
|- 
!Código
|CU_M4_03
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1.Existencia de cuenta administrador en el sistema.
*2.Administrador logueado en el sistema. 
*3.Existencia de equipos en el sistema.

|-
!Condición Final del Éxito
|Equipo editado en el sistema.
|-
!Condición Final de Fallo
|Equipo no editado en el sistema.
|-
!Actor Primario
|Administrador
|-
!Disparador
|Presionar Botón “Modificar Equipo”
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1.El administrador presiona el botón “Editar equipo”.
*2.El sistema muestra la ventana encargada de la edición de equipo.
*3.El administrador edita los datos del equipo y presiona guardar.
*4.El sistema valida que la información introducida sea correcta.
*5.El sistema valida que no haya un equipo con el mismo nombre registrado en el sistema. 
*6.El sistema procede a guardar la información editada del equipo.
*7.El caso de uso termina.

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*3.El administrador presiona el botón “Cancelar”. El caso de uso termina.
*4.Los datos son incorrectos. El sistema muestra el mensaje “Datos incorrectos. Vuelva a introducir los datos”. Se regresa al paso 3.
*5.Ya existe un equipo con el mismo nombre registrado en el sistema. El sistema muestra el mensaje “Ya existe un equipo con el mismo nombre de equipo en el sistema”. Se regresa al paso 3.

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

==='''CU_M5_04: Agregar jugador a equipo'''===
{| 
!Caso de uso
|Agregar jugador a equipo
|- 
!Código
|CU_M4_04
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1.Existencia de cuenta administrador en el sistema.
*2.Administrador logueado en el sistema. 
|-
!Condición Final del Éxito
|Administrador agrega jugador al equipo
|-
!Condición Final de Fallo
|Administrador no agrega jugador al equipo
|-
!Actor Primario
|Administrador
|-
!Disparador
|Presionar Botón “Asociar jugador”
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. .
*2. .
*3. .
*4. 
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*3.1 El Usuario presiona el botón “Cancelar”, el caso de uso termina.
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