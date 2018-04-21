* * ## Modulo 1.9: Estadísticas y predicciones.   
*** 
### Caso de Uso: Sistema debe mostrar estadísticas por jugador. 
### Código: CU_M9_01
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
* > 1.1.1. el usuario debe estar logueado.
* > 1.1.2. El jugador debe estar registrado en la base de datos.


**1.2. Condición final de éxito:**  
>  El usuario visualiza las estadísticas del jugador.
 
**1.3. Condición final de fallo:**  
> El usuario no puede visualizar las estadísticas del jugador.
  
**1.4. Actor primario:**  
> Usuario del sistema.

**1.5. Disparador:**  
> Presionar enlace "Datos de jugador".

#### 2. Escenario principal de éxito
* >2.1. El usuario presiona el enlace “Datos de jugador”.
* >2.2. El sistema muestra la ventana de datos de jugador.
* >2.3. El usuario selecciona el equipo y el jugador.
* >2.4. El sistema busca los datos del jugador en la base de datos
* >2.5. El sistema obtiene todos los datos de los partidos en los que el jugador ha estado involucrado.
* >2.6. El sistema a través de procedimientos matemáticos de suma y promedios obtiene las estadísticas del jugador.
* >2.7. El usuario presiona el botón “enviar”.
* >2.8. El sistema muestra al usuario una tabla de los diferentes partidos en los que el jugador ha participado, con las estadísticas listadas a continuación y la totalización del promedio de todos los partidos y sus cantidades: 
* >2.8.1. Cantidad de goles anotados por partido.
* >2.8.2. Cantidad de asistencias del jugador en el partido en cuestión.
* >2.8.3. Cantidad de minutos por cada gol realizado en un determinado partido.
* >2.8.4. Tiempo total de participación en el partido.
* >2.8.5. Cantidad de remates realizados por partido.
* >2.8.6. Cantidad de tarjetas rojas recibidas por partido.
* >2.8.7. Cantidad de tarjetas amarillas recibidas por partido.
* >2.8.8. Cantidad de faltas recibidas por partido.
* >2.8.9. Cantidad de faltas cometidas por partido.
* >2.8.10. Cantidad de goles recibidos por partido. (Únicamente para aquellos jugadores que desempeñan el papel de porteros).
* >2.8.11. Cantidad de penaltis atajados por partido. (Únicamente para aquellos jugadores que desempeñan el papel de porteros).
* >2.8.12. Portería imbatida en un determinado partido (Únicamente para aquellos jugadores que desempeñan el papel de porteros).
* >El CU termina.

#### 3. Extensiones 
* >2.7.1.  El usuario presionó botón "Cancelar". El caso de uso termina.
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Sistema debe mostrar estadísticas por equipo
### Código: CU_M9_02
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
* > 1.1.1. El usuario debe estar logueado. 
* > 1.1.2.El equipo debe estar registrado en la base de datos. 

**1.2. Condición final de éxito:**  
> Se visualizan las estadísticas del equipo.
 
**1.3. Condición final de fallo:**  
>  No se visualizan las estadísticas del equipo.
  
**1.4. Actor primario:**  
> Usuario del sistema

**1.5. Disparador:**  
>Presionar enlace “Datos del equipo”.

#### 2. Escenario principal de éxito
* > 2.1. El usuario presiona el enlace “Datos del equipo”.
* > 2.2. El sistema muestra la ventana de datos del equipo.
* > 2.3. El usuario selecciona el equipo. 
* > 2.4. El sistema busca los datos del equipo en la base de datos.
* > 2.5. El sistema obtiene todos los datos de los partidos en los que el equipo ha estado involucrado.
* > 2.6. El sistema a través de procedimientos matemáticos de suma y promedios obtiene las estadísticas del equipo.
* > 2.7. El usuario presiona el botón “enviar”.
* > 2.8. El sistema muestra al usuario una tabla de los diferentes partidos en los que el equipo ha participado o está participando, con las estadísticas listadas a continuación y el nombre del estadio en donde se jugó cada partido y la asistencia total de personas al encuentro: 
* > 2.8.1 Valor porcentual de la posesión del balón por dicho equipo en un determinado partido. 
* > 2.8.2 Rendimiento del equipo en un determinado partido evaluado en la escala del 1al 10.
* > 2.8.3 Cantidad de tiros al arco realizados por el equipo en un partido.
* > 2.8.4 Cantidad de saques de esquina realizados por el equipo en un partido.
* > 2.8.5 Cantidad de tarjetas amarillas recibidas en total por un equipo en un partido.
* > 2.8.6 Cantidad de tarjetas rojas recibidas en total por un equipo en un partido.
* > 2.8.7 Cantidad de fueras de juego recibidas en total por un equipo en un partido.
* > 2.8.8 Cantidad total de faltas realizadas por un equipo en un determinado partido.
* > 2.8.9 Cantidad total de faltas recibidas por un equipo en un determinado partido.
* > 2.8.10 Cantidad de goles anotados por un equipo en un determinado partido.
* > 2.8.11 Cantidad de tiros fuera del arco realizados por un equipo en un partido.
* >El CU termina.



#### 3. Extensiones 
* > 2.7.1 El usuario presiono el botón cancelar. El caso de uso termina.

#### 4. Sub-variaciones
#### 5. Planificación 
***

### Caso de Uso: Sistema debe mostrar estadisticas por torneo
### Código:CU_M9_03
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
> El usuario debe estar logueado. 

**1.2. Condición final de éxito:**  
>  Se visualizan las estadísticas del torneo.
 
**1.3. Condición final de fallo:**  
>  No se visualizan las estadísticas del torneo.
  
**1.4. Actor primario:**  
> Usuario del sistema.

**1.5. Disparador:**  
> Presionar botón “Datos de torneo”

#### 2. Escenario principal de éxito
* > 2.1. El usuario presiona el botón “Datos de torneo”
* > 2.2. El sistema busca los datos de los partidos realizados hasta la fecha.
* > 2.3. El sistema busca los datos de los equipos registrados en el sistema.
* > 2.4. El sistema busca los datos de los jugadores registrados en el sistema.
* > 2.5. El sistema a través de procedimientos matemáticos de suma y promedios obtiene las estadísticas del torneo.
* > 2.6. El sistema muestra al usuario las estadísticas siguientes:
* > 2.6.1. Tabla de los mejores anotadores del torneo.
* > 2.6.2. Tabla de los mejores asistidores del torneo.
* > 2.6.3. Tabla con los porteros que han recibido menos goles en el torneo.
* > 2.6.4. Tabla de los equipos con más goles hechos.
* > 2.6.5. Tabla de los equipos con más goles recibidos.

* >El CU termina. 

#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Predicciones por partido.
### Código: CU_M9_04
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
* > 1.1.1. El usuario debe estar logueado. 

**1.2. Condición final de éxito:**  
>  El usuario visualiza las predicciones para el partido seleccionado.
 
**1.3. Condición final de fallo:**  
>  El usuario no visualiza las predicciones para el partido seleccionado. 

**1.4. Actor primario:**  
> Usuario del sistema

**1.5. Disparador:**  
> Presionar botón "Predicciones".

#### 2. Escenario principal de éxito
* > 2.1. El usuario presiona el botón “Predicciones”.
* > 2.2. El sistema muestra la ventana de predicciones.
* > 2.3. El usuario selecciona que tipo de predicción desea ver, si es por equipo o por jugador.
* > 2.4. El usuario selecciona la predicción que desea visualizar y presiona el botón “Enviar”.
* > 2.4.1 ¿Cuántos goles anotará el equipo en el siguiente partido?
* > 2.4.2 ¿Cuántos goles anotará el jugador en el siguiente partido?
* > 2.4.3 ¿Cuál es la probabilidad de que un jugador anote gol en el siguiente partido?
* > 2.4.4 ¿Qué probabilidad hay que un equipo , gane , pierda o empate?
* > 2.4.5 ¿Cuál será el performance en el siguiente partido para el jugador seleccionado?
* > 2.5 Según la predicción seleccionada, a través de procedimientos matemáticos, el sistema carga toda la información correspondiente a esa predicción.
* > 2.6 El sistema muestra la predicción solicitada al usuario.
* >El CU termina.
#### 3. Extensiones 
* > 2.3.1 El usuario presiona la opción cancelar. El caso de uso termina.
* > 2.4.1 El usuario presiona la opción cancelar. El caso de uso termina.

#### 4. Sub-variaciones
#### 5. Planificación 
***