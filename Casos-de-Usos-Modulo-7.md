=='''Modulo 7: Gestión de Partidos y Alineación.'''==

==='''CU_M67_01: Crear Partido'''===

{| class="wikitable"
! style="text-align: center; font-weight: bold;" | Caso de Uso
! CU_M6_01
|-
| colspan="2" style="text-align: center; font-weight: bold;" |''' 1. Precondiciones''' 
|-
| colspan="2" | 
* 1.1.1 Registro de estadios.
* 1.1.2 Registro de equipos.
|-
| style="text-align: center; font-weight: bold;" | '''1.1 Condición Final del Éxito'''
| Se crea un partido.
|-
| style="text-align: center; font-weight: bold;" | '''1.2 Condición Final del Fallo'''
| No se crea el partido.
|-
| style="text-align: center; font-weight: bold;" | '''1.3 Actor Primario'''
| Usuario.
|-
| style="text-align: center; font-weight: bold;" | '''1.4 Disparador'''
| Presionar botón "Crear Partido".
|-
| colspan="2" style="text-align: center; font-weight: bold;" | '''2 Escenario Principal de Éxito'''
|-
| colspan="2" | 
* 2.1 El usuario presiona el botón "Crear Partido".
* 2.2 El sistema muestra el formulario.
* 2.3 El usuario introduce los datos del partido: equipos, fecha, hora y estadio.
* 2.4 El sistema verifica los datos del partido.
* 2.5 El usuario pulsa el botón "Aceptar".
* 2.6 El sistema registra el partido.
|-
| colspan="2" style="text-align: center; font-weight: bold;" | '''3. Extensiones'''
|-
| colspan="2" | 
* 2.4 El formato de fecha no es valido.
* 2.4.1 Los datos necesarios para la creación del partido no existen.
* 2.5 El usuario presionó el botón "Cancelar". El caso de uso termina.
|}

==='''CU_M6_02: Crear Alineación'''===

{| class="wikitable"
! style="text-align: center; font-weight: bold;" | Caso de Uso
! CU_M6_02
|-
| colspan="2" style="text-align: center; font-weight: bold;" |'''1. Precondiciones''' 
|-
| colspan="2" | 
* 1.1.1 Registro de jugadores.
* 1.1.2 Registro de equipos.
|-
| style="text-align: center; font-weight: bold;" | '''1.1 Condición Final del Éxito'''
| Se crea la alineación.
|-
| style="text-align: center; font-weight: bold;" | '''1.2 Condición Final del Fallo'''
| No se crea la alineacion.
|-
| style="text-align: center; font-weight: bold;" | '''1.3 Actor Primario'''
| Usuario.
|-
| style="text-align: center; font-weight: bold;" | '''1.4 Disparador'''
| Presionar botón "Crear Alineación".
|-
| colspan="2" style="text-align: center; font-weight: bold;" | '''2. Escenario Principal de Éxito'''
|-
| colspan="2" | 
* 2.1 El usuario presiona el botón "Crear Alineación".
* 2.2 El sistema muestra el formulario. 
* 2.3 El usuario selecciona los datos de la alineación: equipo y jugadores.
* 2.4 El sistema verifica la existencia de los jugadores.
* 2.5 El usuario pulsa el botón "Aceptar".
* 2.6 El sistema crea la alineación.
|-
| colspan="2" style="text-align: center; font-weight: bold;" | '''3. Extensiones'''
|-
| colspan="2" | 
* 2.4 Los datos necesarios para la creación de alineación no existen.
* 2.5 El usuario presionó botón "Cancelar". El caso de uso termina.
|}

