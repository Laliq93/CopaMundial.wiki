
## **Caso de Uso: Crear Apuesta**
## **Código: CU_M8_01**

## **1. Información Característica**

## **1.1. Pre-condiciones:**
* > 1.1.1 El usuario deberá estar registrado en la app.
* > 1.1.2 El usuario deberá estar dentro de la app.
* > 1.1.3 El usuario deberá estar dentro de la pestaña Apuestas.

## **1.2. Condición final de éxito:**
* > 1.2.1 Usuario crea una nueva apuesta.

## **1.3. Condición final de fallo:**
* > 1.3.1 No se realiza la operación de crear apuesta.


## **1.4. Actor primario:**

 Usuario.

## **1.5. Disparador:**

El usuario presiona el botón "Ver Partido".

## **2. Escenario principal de éxito**
* >2.1 El usuario presiona el botón "Ver Partido".
* >2.2 El sistema direcciona al usuario a la ventana de "Ver Partido" y muestra los logros del partido seleccionado.
* >2.3 El usuario selecciona los logros que desea apostar.
* >2.4 El usuario presiona el botón "Apostar".
* >2.5 El sistema mostrara un mensaje en la pantalla de “¿está seguro que desea realizar esta apuesta?”.
* >2.6 El usuario presiona el botón “aceptar”.
* >2.7 El sistema registra una nueva apuesta._**El caso de uso termina**_.
## **3. Extensiones**
* >2.4 El usuario no selecciona ningún logro.
  * > 2.4.1 El sistema muestra en la pantalla un mensaje de “No ha seleccionado ningún logro para esta apuesta, debe seleccionar al menos un logro”. Se regresa al paso 3.
* >2.4 El usuario selecciona el botón “cancelar”. Se regresa al paso 3.


## **4. Sub-variaciones**
## **5. Planificación**