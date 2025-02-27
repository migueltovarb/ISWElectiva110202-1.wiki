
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

## H008 - Edición de perfil  

_**Descripción**_  
**Yo como** usuario, **quiero** poder editar mi perfil con mi información personal, mis datos de contacto, correo, redes sociales y número **para** mantener mi perfil actualizado.  

_**Criterios de aceptación**_  
- El usuario debe visualizar una sección de perfil con la opción de **editar su información personal**.  
- Los campos editables deben incluir: **nombre, correo electrónico, número de teléfono, redes sociales y foto de perfil**.  
- Al modificar cualquier campo, el usuario debe tener un botón para **guardar los cambios**.  
- Si el usuario intenta salir sin guardar, se debe mostrar una **advertencia de confirmación**.  
- El correo electrónico y número de teléfono deben validarse antes de guardar los cambios.  
- Si el usuario ingresa un correo o número en un formato inválido, se debe mostrar un **mensaje de error**.  
- Se debe notificar al usuario cuando los cambios se guarden correctamente.  

_**Wireframe**_  
![Wireframe - Edición de Perfil](ruta/al/wireframe_edicion_perfil.png)  

_**Mockup**_  
![Mockup - Edición de Perfil](ruta/al/mockup_edicion_perfil.png)  

## H008 - Edición de perfil  

_**Descripción**_  
**Yo como** usuario, **quiero** poder editar mi perfil con mi información personal, mis datos de contacto, correo, redes sociales y número **para** mantener mi perfil actualizado.  

_**Criterios de aceptación**_  
- Cuando se haga clic en la **imagen de perfil**, se mostrará un menú con la opción de acceder a la sección de perfil.  
- Al seleccionar la opción **Perfil**, el usuario será dirigido a la pantalla de edición de perfil.  
- La imagen de perfil **no debe pesar más de 5MB**.  
- El **nombre** no debe contener más de **50 caracteres**.  
- El **correo electrónico** debe contener un **"@"** y un **"."** en su formato.  
- El **correo electrónico** no debe tener más de **100 caracteres**.  
- El **número de celular** debe contener **exactamente 10 dígitos** (ni más ni menos).  
- Los botones de redes sociales deben permitir **vincular la red social con la cuenta** del usuario.  
- El botón de **eliminar cuenta** debe solicitar una **confirmación previa** antes de proceder con la eliminación de la cuenta.  

_**Wireframe**_  
![Wireframe - Edición de Perfil](ruta/al/wireframe_edicion_perfil.png)  

_**Mockup**_  
![Mockup - Edición de Perfil](ruta/al/mockup_edicion_perfil.png)  

## H009 - Ubicación  

_**Descripción**_  
**Yo como** usuario, **quiero** que el sistema detecte mi ubicación automáticamente después de pedirme permiso o poder ingresarla manualmente **para** utilizarla en los pedidos.  

_**Criterios de aceptación**_  
- Al abrir la aplicación, el sistema debe **solicitar permiso** al usuario para acceder a su ubicación.  
- Si el usuario concede permiso, el sistema debe **detectar automáticamente** la ubicación y mostrarla en el campo de texto **"ESCRIBE TU UBICACIÓN AQUÍ"**.  
- Si el usuario **no concede permiso**, el campo de texto **"ESCRIBE TU UBICACIÓN AQUÍ"** debe permanecer **vacío y editable** para que el usuario pueda ingresar su ubicación manualmente.  
- El botón **"Detecta automáticamente tu ubicación"** debe estar **visible y funcional** en todo momento.  
- Al hacer clic en **"Detecta automáticamente tu ubicación"**, el sistema debe solicitar permiso para acceder a la ubicación (si no se ha concedido previamente) y, en caso de ser concedido, mostrar la ubicación detectada en el campo de texto.  
- Si el usuario ingresa **manualmente una ubicación**, esta debe ser **guardada y utilizada** para los pedidos.  
- La ubicación detectada automáticamente o ingresada manualmente debe ser **validada** para asegurarse de que es una **dirección válida** antes de permitir continuar con el pedido.  
- La ubicación ingresada o detectada debe ser **mostrada claramente** en la pantalla de **confirmación del pedido**.  

_**Wireframe**_  
![Wireframe - Ubicación](ruta/al/wireframe_ubicacion.png)  

_**Mockup**_  
![Mockup - Ubicación](ruta/al/mockup_ubicacion.png)  

## H010 - Cupones  

_**Descripción**_  
**Yo como** usuario, **quiero** poder acceder a una lista de cupones que he ganado por el uso de los servicios del restaurante **para** obtener ofertas personalizadas.  

_**Criterios de aceptación**_  
- Al acceder a la sección **"Cupones"**, el usuario debe ver una **lista de los cupones** que ha ganado.  
- Cada cupón debe mostrar claramente su **nombre** (por ejemplo, **"CUPÓN 1", "CUPÓN 2"**) y una **breve descripción** de la oferta o beneficio que ofrece.  
- Los cupones deben estar disponibles para ser **redimidos** al realizar un pedido.  
- Al **seleccionar un cupón** durante el proceso de pedido, el sistema debe aplicar automáticamente el **descuento o beneficio** correspondiente.  
- Si un cupón **no es válido o ha expirado**, el sistema debe mostrar un **mensaje** indicando que el cupón **no puede ser utilizado**.  
- Si un cupón **está expirado o no es válido**, el usuario podrá **desecharlo**.  
- La sección **"Cupones"** debe estar **accesible desde la pantalla de perfil** del usuario.  
- El usuario debe poder ver el **estado de cada cupón** (**activo, expirado, ya utilizado**).  
- Si no hay cupones disponibles, se debe mostrar un mensaje que indique **"No tienes cupones disponibles en este momento"**.  

_**Wireframe**_  
![Wireframe - Cupones](ruta/al/wireframe_cupones.png)  

_**Mockup**_  
![Mockup - Cupones](ruta/al/mockup_cupones.png)  

## H011 - Billetera  

_**Descripción**_  
**Yo como** usuario, **quiero** poder acceder a un servicio de billetera donde pueda agregar mis métodos de pago preferidos **para** que el pago se realice automáticamente cuando haga un pedido.  

_**Criterios de aceptación**_  
- Al acceder a la sección **"Billetera"**, el usuario debe poder ver una **lista de sus métodos de pago registrados**.  
- El usuario debe tener la opción de **agregar un nuevo método de pago** (tarjeta débito/crédito, Visa, etc.).  
- Al agregar un método de pago, el sistema debe **solicitar y validar la información necesaria** (número de tarjeta, fecha de expiración, CVV, etc.).  
- El usuario debe poder **seleccionar un método de pago predeterminado** para que se utilice automáticamente en los pedidos.  
- Durante el proceso de pedido, el sistema debe **utilizar automáticamente** el método de pago predeterminado, a menos que el usuario elija otro manualmente.  
- El usuario debe poder **eliminar o editar un método de pago existente** en cualquier momento.  
- Si no se ha registrado ningún método de pago, la sección **"Billetera"** debe mostrar un mensaje que indique **"No has agregado métodos de pago. Agrega uno para continuar"**.  

_**Wireframe**_  
![Wireframe - Billetera](ruta/al/wireframe_billetera.png)  

_**Mockup**_  
![Mockup - Billetera](ruta/al/mockup_billetera.png)  

## H012 - Cerrar sesión  

_**Descripción**_  
**Yo como** usuario, **quiero** poder cerrar sesión en la plataforma en cualquier momento **para** asegurar mi privacidad y evitar el acceso no autorizado a mi cuenta.  

_**Criterios de aceptación**_  
- El botón o enlace **"Cerrar sesión"** debe estar visible en el menú principal o en la sección de perfil del usuario.  
- Si el usuario **cierra sesión**, el sistema debe **redirigirlo** a la pantalla de **inicio de sesión** o a la página principal no autenticada.  
- Después de cerrar sesión, el usuario **no debe poder acceder** a ninguna funcionalidad que requiera autenticación sin volver a iniciar sesión.  
- El sistema debe **invalidar el token de autenticación o la sesión activa** al cerrar sesión.  
- Si el usuario intenta acceder a una **página restringida después de cerrar sesión**, el sistema debe **redirigirlo automáticamente** a la pantalla de inicio de sesión.  

_**Wireframe**_  
![Wireframe - Cerrar sesión](ruta/al/wireframe_cerrar_sesion.png)  

_**Mockup**_  
![Mockup - Cerrar sesión](ruta/al/mockup_cerrar_sesion.png)  

## H013 - Eliminación de perfil  

_**Descripción**_  
**Yo como** usuario, **quiero** poder eliminar mi perfil de la plataforma **para** ya no utilizar el servicio que provee.  

_**Criterios de aceptación**_  
- El botón **"Eliminar cuenta"** debe estar visible en la sección de perfil del usuario.  
- Al hacer clic en **"Eliminar cuenta"**, el sistema debe mostrar un **mensaje de confirmación** para asegurarse de que el usuario desea eliminar su cuenta.  
- Si el usuario confirma la eliminación, el sistema debe **eliminar todos los datos asociados** a su cuenta de manera permanente.  
- Después de eliminar la cuenta, el usuario debe ser **redirigido** a la pantalla de **inicio de sesión** o a la página principal no autenticada.  
- Si el usuario **cancela la eliminación**, debe permanecer en la pantalla actual sin cambios.  
- El sistema debe **invalidar el token de autenticación o la sesión activa** al eliminar la cuenta.  

_**Wireframe**_  
![Wireframe - Eliminación de perfil](ruta/al/wireframe_eliminacion_perfil.png)  

_**Mockup**_  
![Mockup - Eliminación de perfil](ruta/al/mockup_eliminacion_perfil.png)  

## H014 - Confirmación de eliminación  

_**Descripción**_  
**Yo como** usuario, **quiero** que el sistema me pida una confirmación antes de eliminar mi cuenta **para** evitar pérdidas accidentales de datos.  

_**Criterios de aceptación**_  
- Al presionar el botón **"ELIMINAR CUENTA"**, el sistema debe mostrar un cuadro de confirmación con el mensaje:  
  **"¿ESTÁS SEGURO QUE QUIERES ELIMINAR TU CUENTA? PERDERÁS TODOS TUS DATOS"**.  
- El cuadro de confirmación debe incluir un **botón de deslizar** con la etiqueta **"Desliza para confirmar"**.  
- La cuenta solo debe eliminarse si el usuario **desliza el botón de confirmación completamente**.  
- Si el usuario **no desliza el botón completamente**, la cuenta no debe eliminarse y el cuadro de confirmación debe permanecer visible.  
- Si el usuario **desliza el botón completamente**, el sistema debe **eliminar la cuenta** y **redirigir al usuario** a la pantalla de inicio.  
- Una vez eliminada la cuenta, el usuario **no debe poder acceder nuevamente** con las mismas credenciales.  
- Si el usuario **cierra el cuadro de confirmación sin deslizar**, la eliminación debe cancelarse y el sistema debe permanecer en la pantalla de perfil.  

_**Wireframe**_  
![Wireframe - Confirmación de eliminación](ruta/al/wireframe_confirmacion_eliminacion.png)  

_**Mockup**_  
![Mockup - Confirmación de eliminación](ruta/al/mockup_confirmacion_eliminacion.png) 

