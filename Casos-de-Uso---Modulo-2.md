## **Caso de Uso: Agregar Ciudad**
## **Código: CU_M2_01**

## **1. Información Característica**

## **1.1. Pre-condiciones:**
* > 1.1.1 Usuario-Admin debe estar registrado en el sistema. 

## **1.2. Condición final de éxito:**
* > 1.2.1 Usuario-Admin agrega la ciudad exitosamente.

## **1.3. Condición final de fallo:**
* > 1.3.1 Usuario-Admin no logra agregar la ciudad exitosamente.


## **1.4. Actor primario:**

 Usuario Administrador.

## **1.5. Disparador:**

El usuario-Admin presiona el botón "Agregar ciudad".

## **2. Escenario principal de éxito**
* > 2.1 El usuario-Admin presiona el botón "Agregar ciudad".
* >2.2 El sistema muestra la ventana "Introducir ciudad".
* >2.3 El usuario introduce la información de la ciudad y presiona el botón "Guardar ciudad".
* >2.4  El sistema valida que la sintaxis y/o formato sea correcto, agrega la cuidad y muestra la notificación "Ciudad 
        agregada satisfactoriamente".
* >2.5 El usuario-Admin presiona el botón "Aceptar". _**El caso de uso termina**_.
## **3. Extensiones**
* >2.2 El usuario presiona el botón "Cancelar"._**El caso de uso termina.**_
* >2.4 La información introducida es incorrecta.
   * > 2.4.1 Muestra mensaje de error y regresa al paso 2.3.




## **4. Sub-variaciones**
## **5. Planificación**

******************************************************************************

## **Caso de Uso: Modificar Ciudad**
## **Código: CU_M2_02**

## **1. Información Característica**

## **1.1. Pre-condiciones:**
* > 1.1.1 Usuario-Admin debe estar registrado en el sistema. 
* > 1.1.2 Deben existir ciudades registradas en el sistema.

## **1.2. Condición final de éxito:**
* > 1.2.1 Usuario-Admin modifica la información de la ciudad exitosamente.

## **1.3. Condición final de fallo:**
* > 1.3.1 Usuario-Admin no logra modificar la información de la ciudad exitosamente.


## **1.4. Actor primario:**

 Usuario Administrador.

## **1.5. Disparador:**

El usuario-Admin presiona el botón "Modificar ciudad".

## **2. Escenario principal de éxito**
* >2.1 El usuario-Admin presiona el botón "Modificar ciudad".
* >2.2 El sistema muestra la ventana "Buscar ciudad".
* >2.3 EL usuario-Admin ingresa el nombre de la ciudad a modificar y presiona el botón "Modificar".
* >2.4 El sistema muestra la ventana "Actualizar ciudad"
* >2.5 El usuario-Admin introduce la nueva información de la ciudad y presiona el botón "Guardar".
* >2.6 El sistema valida que la sintaxis y/o formato sean correctos, guarda la nueva información y muestra la 
       notificación "Guardado Exitosamente".
* >2.7 El usuario-Admin presiona el botón "Aceptar". _**El caso de uso termina.**_
## *3. Extensiones**
* >2.1 El usuario presiona el botón "Cancelar"._**El caso de uso termina.**_
* >2.3 El usuario presiona el botón "Cancelar"._**El caso de uso termina.**_
* >2.4 La ciudad introducida no existe en el sistema
       * >2.4.1 Muestra mensaje de error y regresa al paso 3.
* >2.6 Información introducida incorrecta
       * >2.6 Muestra mensaje de error y vuelve al paso 5.
## **4. Sub-variaciones**
## **5. Planificación**
