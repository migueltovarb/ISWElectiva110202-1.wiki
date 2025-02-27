
## H001 - Registro de usuarios mediante correo electrónico

 _**Descripción**_
**Yo como** usuario, **quiero** registrarme en la plataforma utilizando mi cuenta de correo electrónico **para** acceder a todas sus funcionalidades.

 _**Criterios de aceptación**_
- El usuario debe visualizar un formulario de registro con los campos: **Nombre, Correo Electrónico y Contraseña**.
- Todos los campos son **obligatorios** para completar el registro.
- El correo electrónico debe tener un **formato válido**.
- La contraseña debe cumplir con los **requisitos mínimos de seguridad** (ejemplo: mínimo 8 caracteres, incluyendo una letra mayúscula, un número y un carácter especial).
- No se permiten registros con correos **ya utilizados** en la plataforma.
- Si el correo ya está en uso, se mostrará un **mensaje de error** adecuado.
- Si el formato del correo es inválido, se **notificará al usuario**.
- Si la contraseña no cumple con los requisitos, se mostrará un **mensaje indicando los criterios necesarios**.



_**Wireframe**_
![Wireframe - Registro de Usuario](ruta/al/wireframe.png)

_**Mockup**_
![Mockup - Registro de Usuario](ruta/al/mockup.png)

## H002 - Registro de usuarios mediante red social

 _**Descripción**_
**Yo como** usuario, **quiero** registrarme en la plataforma utilizando mis cuentas de redes sociales **para** facilitar el proceso de registro.

 _**Criterios de aceptación**_
- El usuario debe visualizar botones de inicio de sesión con redes sociales compatibles.
- Al hacer clic en un botón, se debe redirigir al usuario a la página de autenticación de la red social correspondiente.
- El usuario debe aceptar los permisos requeridos para compartir su información básica (**nombre, correo electrónico, foto de perfil, etc.**).
- No se permiten registros con correos **ya utilizados** en la plataforma.
- Si el usuario ya tiene una cuenta registrada manualmente, se le debe ofrecer la opción de **vincularla con su red social**.


_**Wireframe**_
![Wireframe - Registro con Red Social](ruta/al/wireframe_redsocial.png)

_**Mockup**_
![Mockup - Registro con Red Social](ruta/al/mockup_redsocial.png)

## H003 - Registro de usuarios mediante teléfono  

_**Descripción**_  
**Yo como** usuario, **quiero** registrarme en la plataforma utilizando mi número de teléfono **para** acceder a todas las funcionalidades de la plataforma.  

_**Criterios de aceptación**_  
- El usuario debe visualizar un formulario de registro con un campo para ingresar su número de teléfono.  
- El número de teléfono debe ser **obligatorio** para completar el registro.  
- Se debe enviar un **código de verificación (OTP)** al número ingresado.  
- El usuario debe ingresar el código OTP para validar su número y completar el registro.  
- No se permiten registros con números de teléfono **ya utilizados** en la plataforma.  
- Si el número ya está en uso, se debe mostrar un **mensaje de error adecuado**.  
- Si el código OTP ingresado es incorrecto, se debe notificar al usuario e impedir el registro.  
- El código OTP debe tener una validez limitada en el tiempo.  

_**Wireframe**_  
![Wireframe - Registro con Teléfono](ruta/al/wireframe_telefono.png)  

_**Mockup**_  
![Mockup - Registro con Teléfono](ruta/al/mockup_telefono.png)  

## H004 - Inicio de sesión a través de correo  

_**Descripción**_  
**Yo como** usuario, **quiero** poder iniciar sesión en la plataforma a través del email **para** acceder a mi cuenta de manera segura.  

_**Criterios de aceptación**_  
- El usuario debe visualizar un formulario de inicio de sesión con los campos: **Correo Electrónico y Contraseña**.  
- Ambos campos son **obligatorios** para iniciar sesión.  
- Si el correo o la contraseña son incorrectos, se debe mostrar un **mensaje de error adecuado**.  
- La contraseña no debe mostrarse en texto plano y debe contar con una opción para visualizarla temporalmente.  
- Si el usuario olvida su contraseña, debe haber un enlace para **recuperar la cuenta**.  
- Si el usuario intenta múltiples accesos fallidos, la cuenta debe bloquearse temporalmente por seguridad.  

_**Wireframe**_  
![Wireframe - Inicio de sesión con Correo](ruta/al/wireframe_login_correo.png)  

_**Mockup**_  
![Mockup - Inicio de sesión con Correo](ruta/al/mockup_login_correo.png)  

## H005 - Inicio de sesión a través de red social  

_**Descripción**_  
**Yo como** usuario, **quiero** poder iniciar sesión en la plataforma a través de una red social **para** acceder rápidamente sin recordar una contraseña adicional.  

_**Criterios de aceptación**_  
- El usuario debe visualizar botones de inicio de sesión con redes sociales compatibles.  
- Al hacer clic en un botón, se debe redirigir al usuario a la página de autenticación de la red social correspondiente.  
- El usuario debe aceptar los permisos requeridos para compartir su información básica (**nombre, correo electrónico, foto de perfil, etc.**).  
- Si la cuenta de la red social ya está vinculada a un usuario registrado, el inicio de sesión debe completarse automáticamente.  
- Si la cuenta no está vinculada, se debe permitir al usuario **crear una cuenta nueva o vincularla a una existente**.  
- Si el usuario rechaza los permisos, se debe mostrar un **mensaje de error** indicando que no se pudo completar el inicio de sesión.  

_**Wireframe**_  
![Wireframe - Inicio de sesión con Red Social](ruta/al/wireframe_login_redsocial.png)  

_**Mockup**_  
![Mockup - Inicio de sesión con Red Social](ruta/al/mockup_login_redsocial.png)  

## H006 - Inicio de sesión a través de teléfono  

_**Descripción**_  
**Yo como** usuario, **quiero** poder iniciar sesión en la plataforma a través de mi número celular **para** acceder utilizando una contraseña adicional.  

_**Criterios de aceptación**_  
- El usuario debe visualizar un formulario de inicio de sesión con un campo para ingresar su **número de teléfono** y su **contraseña**.  
- Ambos campos son **obligatorios** para iniciar sesión.  
- Si el número de teléfono o la contraseña son incorrectos, se debe mostrar un **mensaje de error adecuado**.  
- La contraseña no debe mostrarse en texto plano y debe contar con una opción para visualizarla temporalmente.  
- Si el usuario olvida su contraseña, debe haber un enlace para **recuperar la cuenta**.  
- Si el usuario intenta múltiples accesos fallidos, la cuenta debe bloquearse temporalmente por seguridad.  

_**Wireframe**_  
![Wireframe - Inicio de sesión con Teléfono](ruta/al/wireframe_login_telefono.png)  

_**Mockup**_  
![Mockup - Inicio de sesión con Teléfono](ruta/al/mockup_login_telefono.png)  

## H007 - Cancelar Registro  

_**Descripción**_  
**Yo como** usuario, **quiero** poder cancelar el formulario de registro en cualquier momento **para** evitar completar el proceso si cambio de opinión.  

_**Criterios de aceptación**_  
- El usuario debe visualizar un botón o enlace para **cancelar el registro** en cualquier momento.  
- Al cancelar el registro, el usuario debe ser redirigido a la pantalla anterior o a la página de inicio.  
- No se debe almacenar información parcial del formulario si el usuario cancela el proceso.  
- Si el usuario ha ingresado datos, se debe mostrar un mensaje de confirmación antes de cancelar el registro.  

_**Wireframe**_  
![Wireframe - Cancelar Registro](ruta/al/wireframe_cancelar_registro.png)  

_**Mockup**_  
![Mockup - Cancelar Registro](ruta/al/mockup_cancelar_registro.png)  


