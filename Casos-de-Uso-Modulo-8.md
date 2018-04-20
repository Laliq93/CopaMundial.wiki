
==='''CU_M8_01: Crear Apuesta'''===
{| 
!Caso de uso
|Crear Apuesta
|- 
!Código
|CU_M8_01
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
#El usuario deberá estar registrado en la app.
#El usuario deberá estar dentro de la app.
#El usuario deberá estar dentro de la pestana Apuestas.

|-
!Condición Final del Éxito
|Usuario crea una nueva apuesta.
|-
!Condición Final de Fallo
|No se realiza la operacion de crear apuesta.
|-
!Actor Primario
|Usuario.
|-
!Disparador
|Botón "Ver Partido".
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El usuario presiona el botón "Ver Partido".
# El sistema direcciona al usuario a la ventana de "Ver Partido" y muestra los logros del partido seleccionado.
# El usuario selecciona los logros que desea apostar.
# El usuario presiona el botón "Apostar".
# El sistema mostrara un mensaje en la pantalla de “¿está seguro que desea realizar esta apuesta?”.
# El usuario presiona el botón “aceptar”.
# El sistema registra una nueva apuesta. Fin del caso de uso.

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
4.1 El usuario no selecciona ningún logro <br>
  4.1.1 El sistema muestra en la pantalla un mensaje de “No ha seleccionado ningún logro para esta apuesta, debe seleccionar al menos un logro”. Se regresa al paso 3.  <br>
6.1 El usuario selecciona el botón “cancelar”. Se regresa al paso 3.  <br>

|-
|-
!colspan="2"|Sub-variaciones
|-
|colspan="2"|

|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 24/04/2018
|}