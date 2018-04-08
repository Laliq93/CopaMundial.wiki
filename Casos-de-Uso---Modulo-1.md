* * ## Modulo 1.1: Gestión de Ingreso, Contraseña y Autoregistro.   
*** 
### Caso de Uso: Autoregistrar usuario en el sistema
### Código: CU_M1_01
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
* > 1.1.1. nombre de usuario no utilizado.
* > 1.1.2. formato correcto para el email.
* > 1.1.3. formato correcto para la contraseña.


**1.2. Condición final de éxito:**  
>  El usuario se registró en el sistema.
 
**1.3. Condición final de fallo:**  
> El usuario no pudo registrarse en el sistema.
  
**1.4. Actor primario:**  
> Usuario del sistema.

**1.5. Disparador:**  
> Presionar botón "Registrarse".

#### 2. Escenario principal de éxito
* >2.1. El usuario presiona botón registrase.
* >2.2. El sistema muestra la ventana que contiene el formulario de registro.
* >2.3.  El usuario ingresa sus datos tales como: nombre de usuario, nombre, apellido, correo, contraseña y adjunta su foto. Luego presiona botón "Guardar".
* >2.4.  El sistema valida que la información introducida cumpla con el formato pertinente.
* >El CU termina.
#### 3. Extensiones 
* >2.3.  El usuario presionó botón "Cancelar". El caso de uso termina.
* >2.4.  El formato de contraseña y/o correo es incorrecta.
* >2.4.1 Se muestra mensaje de error y se retorna al paso 2.3.
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Ingresar en el sistema.
### Código: CU_M1_02
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
* > 1.1.1. Usuario registrado en el sistema.
* > 1.1.2. contraseña correcta para el nombre de usuario ingresado.

**1.2. Condición final de éxito:**  
> El usuario ingresó en el sistema.
 
**1.3. Condición final de fallo:**  
> El usuario no pudo ingresar en el sistema.
  
**1.4. Actor primario:**  
> Usuario del sistema

**1.5. Disparador:**  
> Presionar botón "Ingresar".

#### 2. Escenario principal de éxito
* > 2.1. El usuario presiona botón "Ingresar".
* > 2.2. El sistema muestra la ventana que contiene el formulario de inicio de sesión.
* > 2.3. El usuario coloca su nombre de usuario o correo y su contraseña de acceso al sistema, luego presiona botón "Iniciar sesión".
* > 2.4. El sistema valida que la información suministrada por el usuario sea correcta. y lo envía a la ventana de inicio del sistema.
* >El CU termina.
#### 3. Extensiones 
* > 2.3. El usuario presionó botón "Atrás". El caso de uso termina.
* > 2.4.1. El usuario introducido no existe.
* > 2.4.1.1 Se muestra mensaje de error y se retorna al paso 2.3.
* > 2.4.2. La contraseña introducida no es correcta.
* > 2.4.2.1 Se muestra mensaje de error y se retorna al paso 2.3.
#### 4. Sub-variaciones
#### 5. Planificación 
***

### Caso de Uso:
### Código:
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
* > 1.1.1. 
* > 1.1.2. 

**1.2. Condición final de éxito:**  
>
 
**1.3. Condición final de fallo:**  
> 
  
**1.4. Actor primario:**  
> 

**1.5. Disparador:**  
> 

#### 2. Escenario principal de éxito
* > 2.1. 
* > 2.2. 
* > 2.3.
* >El CU termina. 
#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
