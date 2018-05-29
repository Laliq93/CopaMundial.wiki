CASOS DE USO	

Caso de uso: Configurar Perfil, Código: CU-M10-01

1.Información Característica:

1.1. Pre-Condiciones:

1.1.1 El usuario debe haber iniciado sesión.

1.2.1 El usuario debe Estar en la pantalla de perfil.

1.2. Condición final de éxito:

 El usuario edita su perfil.

1.3. Condición final de fallo:

 El usuario no es capaz de editar su perfil.

1.4. Actor primario:

 Usuario.

1.5. Disparador:

 Presionar botón configuración.

2. Escenario principal de éxito:

2.1. El usuario presiona el botón configuración.

2.2. El sistema muestra una ventana con los campos a editar

2.3. El usuario modifica los campos deseados y presiona aceptar

2.4. El sistema valida que los campos tengan el formato correcto, que no estén vacíos en el caso de ser obligatorios y 
muestra un mensaje de éxito.

		El caso de uso termina.

3. Extensiones:

2.3. El usuario presiona el botón cancelar(el caso de uso termina).

2.4. Alguno de los campos no tienen el formato correcto o está vacío un campo obligatorio(se muestra un mensaje de error y 

se retorna al paso 2.3).

4. Sub-Variaciones:

Gestionar Equipo Favorito.

Gestionar Jugadores Favoritos.








Caso de uso: Cambiar Idioma, Código: CU-M10-02

1. Información Característica:

1.1. Pre-Condiciones:

        El usuario debe haber iniciado sesión.

1.2. Condición final de éxito:

	El usuario cambia el idioma de la página.

1.3. Condición final de fallo:

        El usuario no puede cambiar el idioma de la página.

1.4. Actor primario:

	Usuario.

1.5. Disparador:

        El usuario presiona el botón “Idiomas”.

2. Escenario principal de éxito:

2.1. El usuario presiona el botón idiomas

2.2. El sistema muestra la línea de idiomas disponibles.

2.3. El usuario selecciona un idioma de la lista.

2.4. El sistema muestra un mensaje de confirmación

2.5. El usuario presiona aceptar.

2.6. El sistema cambia el idioma.

	El caso de uso termina.

Caso de uso: Cambiar Contraseña, Código: CU-M10-03

1. Información Característica:

1.1. Pre-Condiciones:

        El usuario debe haber iniciado sesión.

1.2. El usuario debe Estar en la pantalla de perfil.

        El usuario presiona el botón de seguridad.

1.3. Condición final de éxito:

	El usuario cambia su contraseña.

1.4. Condición final de fallo:

	El usuario no puede cambiar su contraseña.

1.5. Actor primario:

        Usuario.

1.6. Disparador:

	El usuario presiona el botón cambiar contraseña.

2. Escenario principal de éxito:

2.1. El usuario presiona el botón cambiar contraseña.

2.2. El sistema muestra la ventana de cambio de contraseña

2.3. El usuario ingresa la nueva contraseña, la contraseña a cambiar y presiona aceptar.

2.4. El sistema valida que la contraseña a cambiar sea correcta, que la nueva contraseña tenga el formato requerido y muestra un mensaje de éxito.

	El caso de uso termina.		

3. Extensiones:

2.3	El usuario presiona el botón cancelar(el caso de uso termina)

2.4.1.	La nueva contraseña no tiene el formato requerido(Se muestra un mensaje de error y se devuelve al paso 2.3)

2.4.2.  La contraseña a cambiar es incorrecta(se muestra un mensaje de error y se cierra la sesión del usuario, el caso de 
uso termina).


Caso de uso: Cambiar Correo, Código: CU-M10-04

1. Información Característica:

1.1. Pre-Condiciones:

1.1.1. El usuario debe haber iniciado sesión.

1.1.2. El usuario presiona el botón de seguridad.

1.2. Condición final de éxito:

	El usuario cambia su dirección de correo electrónico.

1.3. Condición final de fallo:

	El usuario no puede cambiar su dirección de correo electrónico.

1.4. Actor primario:

	Usuario.

1.5. Disparador:

	El usuario presiona el botón “Cambiar Correo”.

2. Escenario principal de éxito:

2.1. El usuario presiona el botón “cambiar correo”

2.2. El sistema muestra la ventana de cambio de correo.

2.3. El usuario introduce su contraseña, el nuevo correo y presiona aceptar

2.4. El sistema valida que la contraseña sea correcta, que el correo tenga el formato requerido y muestra un mensaje de 
éxito.

	El caso de uso termina.

3. Extensiones:

2.3. 	El usuario presiona cancelar, el caso de uso termina.

2.4.1.	La contraseña es incorrecta(se muestra un mensaje de error y se cierra la sesión del usuario, el caso de uso 
termina)

2.4.2. El correo no tiene el formato requerido(se muestra un mensaje de error y se va al paso 2.3).

Caso de uso: Desactivar Cuenta Propia, Código: CU-M10-05

1. Información Característica:

1.1. Pre-Condiciones:

1.1.1. El usuario debe haber iniciado sesión.

1.1.2. El usuario debe presionar el botón “seguridad”

1.2. Condición final de éxito:

	La cuenta del usuario cambia su estado a “desactivada”

1.3. Condición final de fallo:

	El usuario no puede desactivar su cuenta.

1.4. Actor primario:

	Usuario

1.5. Disparador:

        El usuario presiona el botón “desactivar cuenta”

2. Escenario principal de éxito:

2.1. El usuario presiona el botón desactivar cuenta.

2.2. El sistema muestra un mensaje de diálogo solicitando la contraseña del usuario

2.3. El usuario ingresa la contraseña y presiona aceptar

2.4. El sistema valida la contraseña y muestra un mensaje de verificación.

2.5. El usuario nuevamente presiona aceptar.

2.6. El sistema desactiva la cuenta del usuario, muestra un mensaje de éxito y cierra la sesion activa. 

        El caso de uso termina.

Extensiones:

2.3,2.5. El usuario presiona cancelar(el caso de uso termina).

2.4. La contraseña es incorrecta(el sistema muestra un mensaje de error y se cierra la sesión del usuario).

Caso de uso: Crear Usuario Administrador, Código: CU-M10-06

1.Información Característica:

1.1. Pre-Condiciones:

1.1.1. El usuario administrador debe haber ingresado al sistema

1.1.2. El usuario administrador debe presionar el botón "Gestionar Usuarios"

Condición final de éxito:

       El administrador crea un nuevo usuario administrador.

Condición final de fallo:

       No es posible crear un nuevo administrador.

Actor primario:

       Usuario Administrador.

Disparador:

       El usuario presiona el botón "Crear nuevo usuario administrador". 

2. Escenario principal de éxito:

2.1. El usuario presiona el botón "Crear nuevo usuario administrador". 

2.2. El sistema muestra la ventana de creación de usuario administrador.

2.3. El usuario ingresa los datos de la nueva cuenta y presiona aceptar.

2.4. El sistema valida que los datos tengan el formato requerido, que no estén en uso en caso de ser únicos (correo 
electrónico) y crea la cuenta

      El caso de uso termina.

3. Extensiones:

2.4. Alguno de los campos ingresados tiene un error de formato o el correo esta repetido, se devuelve al paso 2.3

Caso de uso: Gestionar cuentas de usuarios, Código: CU-M10-07

1. Información Característica:

1.1. Pre-Condiciones:

1.1.1. El usuario administrador debe haber ingresado al sistema
 
1.1.2. El usuario administrador debe presiono el botón "Gestionar usuarios".

1.2.Condición final de éxito:

 El usuario cambia el estado de los usuarios.

1.3. Condición final de fallo:

 El administrador no puede cambiar el estado de los usuarios

1.4. Actor primario:

 Usuario administrador. 

1.5. Disparador:

 El usuario administrador debe presiono el botón "usuarios activos" o "usuarios inactivos".

2. Escenario principal de éxito:

2.1. El usuario administrador debe presiono el botón "usuarios activos" o "usuarios inactivos".

2.2. El sistema carga la lista de usuarios.

2.3. El Usuario administrador cambia el estado de un usuario entre activo e inactivo presionando el botón de “Estado” en 
la columna de “Acción”

 El caso de uso termina.

Caso de uso: Gestionar Equipo Favorito, Código: CU-M10-08

1.Información Característica:
1.1. Pre-Condiciones:
 
El usuario debe encontrarse en el caso de uso “Configurar Perfil”

1.2. Condición final de éxito:

 El usuario añade o elimina países de su lista de favoritos.

1.3. Condición final de fallo:
 El usuario no puede editar su lista de jugadores paises.

1.4. Actor primario:

 Usuario.

1.5. Disparador:

El usuario presiona el botón “Países Favoritos”.

2. Escenario principal de éxito:

2.1. El usuario presiona el botón “Países Favoritos”.

2.2. El Sistema muestra la ventana de “Selección de países”

2.3 El Usuario marca o desmarca países de su lista de países favoritos presionando el botón de “Estado” en la columna de “Acción”

2.4. El sistema añade o excluye países de la lista de favoritos.

3.Extensiones:

2.3. El usuario puede buscar por nombres los países.


Caso de uso: Gestionar Jugadores Favoritos, Código: CU-M10-09

1. Información Característica:

1.1.Pre-Condiciones:

 El usuario debe encontrarse en el caso de uso “Configurar Perfil”

1.2.Condición final de éxito:

El usuario añade o elimina jugadores de su lista de favoritos.

1.3.Condición final de fallo: 

El usuario no puede editar su lista de jugadores favoritos.

1.4.Actor primario:	

Usuario

1.5.Disparador:

El usuario presiona el botón “Jugadores Favoritos”

2.Escenario principal de éxito:

2.1.El usuario presiona el botón “Jugadores Favoritos”.

2.2.El Sistema muestra la ventana de gestión de jugadores

2.3.El Usuario marca o desmarca jugadores de su lista de favoritos presionando el botón de “Estado” en la columna de “Acción”

2.4.El sistema añade o excluye jugadores de la lista de favoritos.

3.Extensiones:

2.3.1 El usuario puede filtrar la búsqueda por nombre, apellido y el país que representan los jugadores.