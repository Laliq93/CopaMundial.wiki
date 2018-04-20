* * ## Modulo 1.5: Estadísticas y predicciones.   
*** 
### Caso de Uso: Sistema debe mostrar estadísticas por jugador. 
### Código: CU_M9_01
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
* > 1.1.1. Estar logueado.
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
* >2.8. El sistema muestra las estadísticas al usuario, el caso de uso termina.

* >El CU termina.
#### 3. Extensiones 
* >7.1.  El usuario presionó botón "Cancelar". El caso de uso termina.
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
* > 2.8. El sistema muestra las estadísticas al usuario, el caso de uso termina.

#### 3. Extensiones 
* > 7.1 El usuario presiono el botón cancelar. El caso de uso termina.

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
* > 2.5. Según la predicción seleccionada, a través de procedimientos matemáticos, el sistema carga toda la información correspondiente a esa predicción.
* > 2.6. El sistema muestra la predicción solicitada al usuario. El caso de uso termina.

* >El CU termina.
#### 3. Extensiones 
* > 3.1 El usuario presiona la opción cancelar. El caso de uso termina.
4.1 El usuario presiona la opción cancelar. El caso de uso termina.

#### 4. Sub-variaciones
#### 5. Planificación 
***