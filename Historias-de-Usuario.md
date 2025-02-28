| **ID**   | **H023 - Pasar a confirmación de pedido** |
|----------|----------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** poder proceder a la confirmación de mi pedido **para** continuar con el pago y la solicitud del pedido. |
| **Criterios de aceptación** | - El usuario podrá **pasar a confirmar el pedido** dándole al botón **"PASAR A PAGO"**. <br> - **El carrito no puede estar vacío** para proceder a la confirmación. |
| **Mockup** | ![Mockup - Confirmación de pedido](ruta/al/mockup_confirmacion_pedido.png) |

| **ID**   | **H024 - Refresco de catálogo** |
|----------|----------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** que el catálogo se actualice cuando yo lo decida **para** refrescar el catálogo de productos y visualizar más opciones de las ya contempladas. |
| **Criterios de aceptación** | - Debe haber un botón de **"Actualizar catálogo"** en la pantalla del catálogo. <br> - Al presionar el botón, el sistema debe **recargar la lista de productos disponibles** sin necesidad de recargar toda la aplicación. <br> - Si hay nuevos productos disponibles, estos deben **aparecer automáticamente en la lista**. <br> - Si no hay cambios en el catálogo, el sistema debe mostrar un mensaje **"No hay nuevos productos disponibles"**. |
| **Mockup** | ![Mockup - Refresco de catálogo](ruta/al/mockup_refresco_catalogo.png) |

| **ID**   | **H025 - Visualización de pedidos pendientes** |
|----------|-----------------------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** poder ver los pedidos que aún no han sido entregados **para** hacer seguimiento de su estado. |
| **Criterios de aceptación** | - Debe haber una sección de **"Pedidos pendientes"** accesible desde el menú principal. <br> - La lista de pedidos pendientes debe mostrar: <br> &nbsp;&nbsp; ◦ **Número de pedido**. <br> &nbsp;&nbsp; ◦ **Estado del pedido**: "Cocinando", "En camino" o "Espera a confirmar". <br> - El usuario debe tener un botón **"Confirmar entrega"** para marcar el pedido como recibido. <br> - Una vez confirmado, el pedido debe **desaparecer de la lista de pedidos pendientes**. |
| **Mockup** | ![Mockup - Pedidos pendientes](ruta/al/mockup_pedidos_pendientes.png) |

| **ID**   | **H026 - Pagos** |
|----------|------------------|
| **Descripción** | **Yo como** usuario, **quiero** poder realizar el pago de mis pedidos de manera segura con diferentes métodos de pago disponibles **para** continuar con mi pedido de forma correcta. |
| **Criterios de aceptación** | - El usuario debe poder **seleccionar un método de pago** antes de proceder. <br> - Se deben soportar diferentes opciones de pago: <br> &nbsp;&nbsp; ◦ **Tarjeta de crédito/débito**. <br> &nbsp;&nbsp; ◦ **Billetera virtual**. <br> &nbsp;&nbsp; ◦ **Pago en efectivo**. <br> - Antes de pagar, debe mostrarse un **resumen del pedido** con los productos y el total a pagar. <br> - Al completar el pago, el usuario debe recibir una **confirmación con los detalles de la compra**. |
| **Mockup** | ![Mockup - Pagos](ruta/al/mockup_pagos.png) |

| **ID**   | **H027 - Confirmación de pedido** |
|----------|----------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** recibir un aviso de confirmación de que el pedido ha llegado correctamente **para** asegurar que el pedido me llegue a mí. |
| **Criterios de aceptación** | - Cuando el pedido haya sido **entregado exitosamente**, el sistema debe mostrar un **mensaje de confirmación** en la pantalla de "Pedidos Pendientes". <br> - El mensaje de confirmación debe incluir el texto: **"TU PEDIDO HA LLEGADO EXITOSAMENTE"**. <br> - El mensaje de confirmación debe ser **visible y claro**, utilizando un diseño llamativo (por ejemplo, un **popup o una notificación destacada**). <br> - El sistema debe **enviar una notificación push o un correo electrónico** de confirmación al usuario cuando el pedido haya sido entregado. <br> - El estado del pedido en la sección **"Pedidos Pendientes"** debe actualizarse automáticamente a **"Entregado"** después de la confirmación. <br> - Si el pedido **no se ha entregado correctamente**, el sistema debe mostrar un **mensaje de error** o un estado que indique que hubo un problema con la entrega. <br> - El usuario debe poder ver el **historial de pedidos entregados** en la sección **"Historial Pedidos"**, con el estado **"Entregado"**. |
| **Mockup** | ![Mockup - Confirmación de pedido](ruta/al/mockup_confirmacion_pedido.png) |

| **ID**   | **H028 - Programación de pedidos** |
|----------|----------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** poder programar un pedido con anticipación **para** recibirlo en la fecha y hora que me convenga. |
| **Criterios de aceptación** | - En la sección **"Programación de Pedidos"**, el usuario debe poder seleccionar una **fecha y hora** para la entrega del pedido. <br> - El sistema debe mostrar un **calendario interactivo** donde el usuario pueda elegir la fecha de entrega. <br> - El usuario debe poder seleccionar una **hora de entrega** dentro de un rango de horas disponibles. <br> - Después de seleccionar la fecha y hora, el usuario debe recibir una **confirmación visual** de la programación del pedido. <br> - El sistema debe mostrar la disponibilidad de reserva a través del apartado, indicando **"Pedidos disponibles"** cuando se pueda hacer nuevos pedidos y **"Pedidos no disponibles"** cuando no haya disponibilidad. <br> - Al presionar **productos**, el usuario será dirigido al **catálogo de comidas**, donde podrá seleccionar los artículos que desea agregar al pedido programado. <br> - El usuario deberá **continuar con el flujo de pago** para confirmar y reservar el pedido programado. |
| **Mockup** | ![Mockup - Programación de pedidos](ruta/al/mockup_programacion_pedidos.png) |

| **ID**   | **H029 - Generación de factura automática** |
|----------|----------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** recibir una factura automática después de completar mi compra **para** tener un registro de mi gasto. |
| **Criterios de aceptación** | - Generación **automática** de una factura una vez **confirmado el pago**. <br> - La factura debe incluir los **detalles del pedido**, como productos comprados, precios y total pagado. <br> - Debe estar disponible en **formato digital** para descarga o impresión. <br> - Incluir un botón **"Imprimir"** en la interfaz. |
| **Mockup** | ![Mockup - Generación de factura](ruta/al/mockup_factura.png) |

| **ID**   | **H030 - Ver estado de pedido** |
|----------|----------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** poder ver en qué estado se encuentra mi pedido (**preparación, en camino, entregado**) **para** hacer seguimiento en tiempo real. |
| **Criterios de aceptación** | - Debe haber una **lista de pedidos pendientes**, mostrando el **número de pedido** y su **estado**. <br> - Los estados pueden incluir: **"Cocinando", "En camino" y "Espera a confirmar"**. <br> - El usuario debe tener la opción de **confirmar la llegada del pedido** con un botón. <br> - Una vez **confirmado**, el pedido debe **desaparecer** de la lista de pendientes. |
| **Mockup** | ![Mockup - Ver estado de pedido](ruta/al/mockup_estado_pedido.png) |

| **ID**   | **H031 - Visualización de pedidos finalizados** |
|----------|-----------------------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** poder ver una lista de mis pedidos anteriores **para** revisar mis compras pasadas. |
| **Criterios de aceptación** | - Mostrar una **lista de pedidos finalizados** con los siguientes datos: <br> &nbsp;&nbsp; - **Número de pedido** <br> &nbsp;&nbsp; - **Precio total** <br> &nbsp;&nbsp; - **Fecha de compra** <br> &nbsp;&nbsp; - **Opción para dejar una reseña** <br> - Permitir al usuario **consultar detalles** de cada pedido finalizado. <br> - Opción para **descargar o visualizar la factura** de cada compra. <br> - La lista debe estar **ordenada por fecha**, mostrando los pedidos **más recientes primero**. |
| **Mockup** | ![Mockup - Visualización de pedidos finalizados](ruta/al/mockup_pedidos_finalizados.png) |

| **ID**   | **H032 - Visualización de factura virtual** |
|----------|-------------------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** poder acceder a mis facturas electrónicas dentro de la plataforma **para** revisar los detalles de mis compras. |
| **Criterios de aceptación** | - Mostrar una **sección de facturas electrónicas** accesible desde la plataforma. <br> - Cada factura debe incluir: <br> &nbsp;&nbsp; - **Número de factura** <br> &nbsp;&nbsp; - **Fecha de emisión** <br> &nbsp;&nbsp; - **Detalle de los productos adquiridos** <br> &nbsp;&nbsp; - **Total pagado** <br> &nbsp;&nbsp; - **Método de pago utilizado** <br> - Opción para **descargar o imprimir la factura** en formato PDF. <br> - La factura debe poder **visualizarse directamente** sin necesidad de descarga. <br> - Debe estar **vinculada a la sección de pedidos finalizados**. |
| **Mockup** | ![Mockup - Visualización de factura virtual](ruta/al/mockup_factura_virtual.png) |

| **ID**   | **H033 - Impresión de factura física** |
|----------|----------------------------------------|
| **Descripción** | **Yo como** usuario, **quiero** poder descargar e imprimir una copia física de mi factura **para** poder tenerla presencialmente en caso de que la necesite. |
| **Criterios de aceptación** | - Mostrar una **sección de facturas electrónicas** accesible desde la plataforma. <br> - Cada factura debe incluir: <br> &nbsp;&nbsp; - **Número de factura** <br> &nbsp;&nbsp; - **Fecha de emisión** <br> &nbsp;&nbsp; - **Detalle de los productos adquiridos** <br> &nbsp;&nbsp; - **Total pagado** <br> &nbsp;&nbsp; - **Método de pago utilizado** <br> - Opción para **descargar o imprimir la factura** en formato PDF. <br> - La factura debe poder **visualizarse directamente** sin necesidad de descarga. <br> - Debe estar **vinculada a la sección de pedidos finalizados**. |
| **Mockup** | ![Mockup - Impresión de factura física](ruta/al/mockup_impresion_factura.png) |

| **ID**   | **H034 - Visualizar panel de administrador** |
|----------|---------------------------------------------|
| **Descripción** | **Yo como** administrador, **quiero** poder acceder a un panel de control con toda la información de la plataforma **para** gestionar los pedidos y usuarios. |
| **Criterios de aceptación** | - El administrador debe poder acceder a un **panel de control** con opciones clave para la gestión de la plataforma. <br> - El panel debe incluir las siguientes secciones: <br> &nbsp;&nbsp; - **Gestión de usuarios** <br> &nbsp;&nbsp; - **Control de stock** <br> &nbsp;&nbsp; - **Pedidos pendientes** <br> &nbsp;&nbsp; - **Facturas** <br> &nbsp;&nbsp; - **Ganancias** <br> &nbsp;&nbsp; - **Historial de pedidos** <br> &nbsp;&nbsp; - **Catálogo** <br> &nbsp;&nbsp; - **Ofertas** <br> &nbsp;&nbsp; - **Domiciliarios** <br> - La interfaz debe permitir una **navegación fluida** entre estas secciones. |
| **Mockup** | ![Mockup - Visualizar panel de administrador](ruta/al/mockup_panel_admin.png) |

