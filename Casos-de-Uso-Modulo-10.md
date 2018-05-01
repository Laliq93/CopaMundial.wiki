Caso de Uso: Actualizar información personal  Código: CU_M10_01
1. Información Característica

   1.1. Pre-condiciones:

      1.1.1. El usuario debe haber ingresado al sistema.

      1.1.2. El usuario debe estar en la pantalla de perfil.

   1.2. Condición final de éxito:

     El usuario actualiza su información personal.

   1.3. Condición final de fallo:

     El usuario no puede actualizar su información personal.

   1.4. Actor primario:

     Usuario del sistema.

   1.5. Disparador:

     Presionar botón "Configuración(identificado con el símbolo de un engranaje)".

2. Escenario principal de éxito

   2.1. El usuario presiona el botón opciones.

   2.2. El sistema muestra una lista de opciones disponibles.

   2.3. El usuario selecciona la opción configuración.

   2.4. El sistema muestra la ventana de configuración de perfil.

   2.5. El usuario cambia los atributos deseados y presiona aceptar.

   2.6. El sistema valida que los campos tengan el formato correcto y que no estén vacíos en el caso de ser obligatorios.
     
   El Caso de uso termina.

3. Extensiones
   
2.5. El usuario presiona el botón "Cancelar". El caso de uso termina.

2.6. Algún campo no tiene el formato necesario o algún campo obligatorio esta vacío.

2.6.1 Se muestra mensaje de error y se retorna al paso 2.5.

4. Sub-variaciones
5. Planificación

-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0


Caso de Uso: Actualizar Contraseña Código: CU_M10_02
1. Información Característica

   1.1. Pre-condiciones:

     1.1.1. El usuario debe haber ingresado al sistema.

     1.1.2. El usuario debe estar en la pantalla de perfil.

   1.2. Condición final de éxito:

     El usuario actualiza su contraseña.

   1.3. Condición final de fallo:

     El usuario no puede actualizar su contraseña.

   1.4. Actor primario:

     Usuario del sistema.

   1.5. Disparador:

     Presionar botón "Cambiar contraseña".

2. Escenario principal de éxito

   2.1. El usuario presiona el botón opciones.

   2.2. El sistema muestra una lista de opciones disponibles.

   2.3. El usuario selecciona la opción Seguridad.

   2.4. El sistema muestra la ventana de Configuración de seguridad.

   2.5. El usuario elige la opción cambiar contraseña.

   2.6. El sistema muestra una ventana solicitando la nueva contraseña y una verificación de la anterior
     
   2.7. El usuario introduce las contraseñas solicitadas y presiona el botón "cambiar contraseña"

   2.8. El sistema valida que la contraseña sea correcta y que la nueva contraseña tenga el formato requerido.

El Caso de uso termina.

3. Extensiones
   
   2.5. El usuario presionó botón "Atrás". El caso de uso termina.

   2.7.1. El usuario presiona el botón "Cancelar". El caso de uso termina.

   2.7.2. Algún campo no tiene el formato necesario.

   2.7.2.1. Se muestra mensaje de error y se retorna al paso 2.6.

   2.7.3. La contraseña en el campo "contraseña anterior" no coincide con la del usuario.

   2.7.3.1. Se cierra la sesión y se envía un correo de advertencia de intento fallido de cambio de contraseña a la dirección de correo del usuario.

4. Sub-variaciones
5. Planificación


-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0


Caso de Uso: Actualizar Correo Electrónico Código: CU_M10_03
1. Información Característica

   1.1. Pre-condiciones:

     1.1.1. El usuario debe haber ingresado al sistema.

     1.1.2. El usuario debe estar en la pantalla de perfil.

   1.2. Condición final de éxito:

     El usuario actualiza su dirección de correo electrónico.

   1.3. Condición final de fallo:

     El usuario no puede actualizar su dirección de correo electrónico.

   1.4. Actor primario:

     Usuario del sistema.

   1.5. Disparador:

     Presionar botón "Cambiar Correo".

2. Escenario principal de éxito

   2.1. El usuario presiona el botón opciones.

   2.2. El sistema muestra una lista de opciones disponibles.

   2.3. El usuario selecciona la opción Seguridad.

   2.4. El sistema muestra la ventana de Configuración de seguridad.

   2.5. El usuario elige la opción cambiar correo.

   2.6. El sistema muestra una ventana solicitando la contraseña del usuario y la nueva dirección de correo electrónico.
     
   2.7. El usuario introduce la contraseña, el nuevo correo electrónico y presiona el botón "aceptar"

   2.8. El sistema valida que el campo de correo tenga el formato necesario y que la contraseña sea correcta.

El Caso de uso termina.

3. Extensiones
   
   2.5. El usuario presionó botón "Atrás". El caso de uso termina.

   2.7.1. El usuario presiona el botón "Cancelar". El caso de uso termina.

   2.7.2. El correo electrónico no tiene el formato requerido.

   2.7.2.1. Se muestra mensaje de error y se retorna al paso 2.6.

   2.7.3. El usuario introduce una contraseña incorrecta.

   2.7.3.1 Se cierra la sesión y se envía un correo de advertencia de intento fallido de cambio de correo a la dirección de correo del usuario. El caso de uso termina.

   2.7.4. El correo electrónico brindado ya está siendo utilizado

   2.7.4.1 Se muestra un mensaje de error y se retorna al paso 2.6.

4. Sub-variaciones
5. Planificación


-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0-----0


Caso de Uso: Desactivar Cuenta Código: CU_M10_04
1. Información Característica

   1.1. Pre-condiciones:

     1.1.1. El usuario debe haber ingresado al sistema.

     1.1.2. El usuario debe estar en la pantalla de perfil.

   1.2. Condición final de éxito:

     El usuario cambia el estado de su cuenta a “desactivada”.

   1.3. Condición final de fallo:

     El usuario no puede desactivar su cuenta.

   1.4. Actor primario:

     Usuario del sistema.

   1.5. Disparador:

     Presionar botón "Desactivar mi cuenta".

2. Escenario principal de éxito

   2.1. El usuario presiona el botón opciones.

   2.2. El sistema muestra una lista de opciones disponibles.

   2.3. El usuario selecciona la opción Seguridad.

   2.4. El sistema muestra la ventana de Configuración de seguridad.

   2.5. El usuario elige la opción Desactivar cuenta.

   2.6. El sistema muestra una ventana de alerta.
     
   2.7. El usuario presiona el botón "aceptar".

   2.8. El sistema muestra una ventana solicitando la contraseña del usuario.
   
   2.9. El usuario introduce la contraseña y presiona “aceptar”.

   2.10. El sistema valida la contraseña y envía un mensaje de alerta.

   2.11. El cliente presiona aceptar.

   2.12. El sistema muestra un mensaje de éxito y cierra la sesión del usuario.
El Caso de uso termina.

3. Extensiones
   
   2.5. El usuario presiona el botón "Atrás". El caso de uso termina.

   2.7. El usuario presiona el botón "Atrás". El caso de uso termina.

   2.9. El usuario presiona el botón "Atrás". El caso de uso termina.

   2.10. La clave brindada no coincide con la del usuario, se cierra la sesión y se envía un mensaje de alerta a la dirección de correo del usuario. El caso de uso termina.

   2.11. El usuario presiona el botón "Cancelar". El caso de uso termina.

4. Sub-variaciones
5. Planificación


