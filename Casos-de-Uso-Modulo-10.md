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
2.4. El sistema valida que los campos tengan el formato correcto, que no estén vacíos en el caso de ser obligatorios y muestra un mensaje de éxito.
		El caso de uso termina.
3. Extensiones:
2.3. El usuario presiona el botón cancelar(el caso de uso termina).
2.4. Alguno de los campos no tienen el formato correcto o está vacío un campo obligatorio(se muestra un mensaje de error y se retorna al paso 2.3).
4. Sub-Variaciones:
Gestionar Equipo Favorito.
Gestionar Jugadores Favoritos.








Caso de uso: Cambiar Idioma, Código: CU-M10-02

Información Característica:
Pre-Condiciones:
El usuario debe haber iniciado sesión.
Condición final de éxito:
		El usuario cambia el idioma de la página.
Condición final de fallo:
El usuario no puede cambiar el idioma de la página.
Actor primario:
	Usuario.
Disparador:
El usuario presiona el botón “Idiomas”.


Escenario principal de éxito:
El usuario presiona el botón idiomas
El sistema muestra la línea de idiomas disponibles.
El usuario selecciona un idioma de la lista.
El sistema muestra un mensaje de confirmación
El usuario presiona aceptar.
El sistema cambia el idioma.
	El caso de uso termina.

Caso de uso: Cambiar Contraseña, Código: CU-M10-03

Información Característica:
Pre-Condiciones:
El usuario debe haber iniciado sesión.
El usuario debe Estar en la pantalla de perfil.
El usuario presiona el botón de seguridad.
Condición final de éxito:
	El usuario cambia su contraseña.
Condición final de fallo:
	El usuario no puede cambiar su contraseña.
Actor primario:
Usuario.
Disparador:
	El usuario presiona el botón cambiar contraseña.
Escenario principal de éxito:
El usuario presiona el botón cambiar contraseña.
El sistema muestra la ventana de cambio de contraseña
El usuario ingresa la nueva contraseña, la contraseña a cambiar y presiona aceptar.
El sistema valida que la contraseña a cambiar sea correcta, que la nueva contraseña tenga el formato requerido y muestra un mensaje de éxito.
	El caso de uso termina.
		
Extensiones:
2.3	El usuario presiona el botón cancelar(el caso de uso termina)
2.4.1.	La nueva contraseña no tiene el formato requerido(Se muestra un mensaje de error y se devuelve al paso 2.3)
2.4.2. La contraseña a cambiar es incorrecta(se muestra un mensaje de error y se cierra la sesión del usuario, el caso de uso termina).


Caso de uso: Cambiar Correo, Código: CU-M10-04

Información Característica:
Pre-Condiciones:
El usuario debe haber iniciado sesión.
El usuario debe Estar en la pantalla de perfil.
el usuario presiona el botón de seguridad.
Condición final de éxito:
	El usuario cambia su dirección de correo electrónico.
Condición final de fallo:
	El usuario no puede cambiar su dirección de correo electrónico.
Actor primario:
	Usuario.
Disparador:
	El usuario presiona el botón “Cambiar Correo”.
Escenario principal de éxito:
El usuario presiona el botón “cambiar correo”
El sistema muestra la ventana de cambio de correo.
El usuario introduce su contraseña, el nuevo correo y presiona aceptar
El sistema valida que la contraseña sea correcta, que el correo tenga el formato requerido y muestra un mensaje de éxito.
	El caso de uso termina.
Extensiones:
2.3. 	El usuario presiona cancelar, el caso de uso termina.
2.4.1.	La contraseña es incorrecta(se muestra un mensaje de error y se cierra la sesión del usuario, el caso de uso termina)
2.4.2. El correo no tiene el formato requerido(se muestra un mensaje de error y se va al paso 2.3).




Caso de uso: Desactivar Cuenta Propia, Código: CU-M10-05

Información Característica:
Pre-Condiciones:
El usuario debe haber iniciado sesión.
El usuario debe Estar en la pantalla de perfil.
El usuario debe presionar el botón “seguridad”
Condición final de éxito:
	La cuenta del usuario cambia su estado a “desactivada”
Condición final de fallo:
	El usuario no puede desactivar su cuenta.
Actor primario:
	Usuario
Disparador:
El usuario presiona el botón “desactivar cuenta”


Escenario principal de éxito:
El usuario presiona el botón desactivar cuenta.
El sistema muestra un mensaje de diálogo solicitando la contraseña del usuario
El usuario ingresa la contraseña y presiona aceptar
El sistema valida la contraseña y muestra un mensaje de verificación.
El usuario nuevamente presiona aceptar.
El sistema desactiva la cuenta del usuario, muestra un mensaje de éxito y cierra la sesion activa. 
El caso de uso termina.
Extensiones:
	2.3,2.5. El usuario presiona cancelar(el caso de uso termina).
2.4. 	La contraseña es incorrecta(el sistema muestra un mensaje de error y                se cierra la sesión del usuario).




Caso de uso: Crear Usuario Administrador, Código: CU-M10-06

Información Característica:
Pre-Condiciones:
El usuario debe haber iniciado sesión.
El usuario debe Estar en la pantalla de perfil.
Condición final de éxito:
Condición final de fallo:
Actor primario:
Disparador:


Escenario principal de éxito:
Extensiones:
Sub-Variaciones:
Planificación:




Caso de uso: Gestionar cuentas de usuarios, Código: CU-M10-07

Información Característica:
Pre-Condiciones:
El usuario debe haber iniciado sesión.
El usuario debe Estar en la pantalla de perfil.
Condición final de éxito:
Condición final de fallo:
Actor primario:
Disparador:


Escenario principal de éxito:
Extensiones:
Sub-Variaciones:
Planificación:









Caso de uso: Gestionar Equipo Favorito, Código: CU-M10-08

Información Característica:
Pre-Condiciones:
El usuario debe encontrarse en el caso de uso “Configurar Perfil”
Condición final de éxito:
	El usuario añade o elimina países de su lista de favoritos.
Condición final de fallo:
	El usuario no puede editar su lista de jugadores paises.
Actor primario:
	Usuario.
Disparador:
El usuario presiona el botón “Países Favoritos”.
Escenario principal de éxito:
El usuario presiona el botón “Países Favoritos”.
El Sistema muestra la ventana de “Selección de países”
El Usuario marca o desmarca países de su lista de países favoritos presionando el botón de “Estado” en la columna de “Acción”
El sistema añade o excluye países de la lista de favoritos.
Extensiones:
2.3.	El usuario puede buscar por nombres los países.
Sub-Variaciones:
Planificación:




Caso de uso: Gestionar Jugadores Favoritos, Código: CU-M10-09

Información Característica:
Pre-Condiciones:
El usuario debe encontrarse en el caso de uso “Configurar Perfil”
Condición final de éxito:
El usuario añade o elimina jugadores de su lista de favoritos.
Condición final de fallo: 
El usuario no puede editar su lista de jugadores favoritos.
Actor primario:	
Usuario
Disparador:
El usuario presiona el botón “Jugadores Favoritos”


Escenario principal de éxito:
El usuario presiona el botón “Jugadores Favoritos”.
El Sistema muestra la ventana de gestión de jugadores
El Usuario marca o desmarca jugadores de su lista de favoritos presionando el botón de “Estado” en la columna de “Acción”
El sistema añade o excluye jugadores de la lista de favoritos.
Extensiones:
2.3.1 El usuario puede filtrar la búsqueda por nombre, apellido y el país que representan los jugadores.
Sub-Variaciones:
Planificación:
