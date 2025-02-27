

# 1. [Asegurar identidad (SEGURIDAD):](https://github.com/migueltovarb/ISWElectiva110202-1/wiki/Escenarios-de-calidad#escenario-de-calidad-ec001---seguridad)
 sistema debe garantizar la identidad de los usuarios que ingresan a realizar operaciones en el sistema.

# 2. Confidencialidad de los datos (SEGURIDAD):
 El sistema debe garantizar la confidencialidad de los datos transmitidos desde las maquinas clientes y el servidor.

# 3. Autenticación y Autorización (SEGURIDAD):
 Implementar autenticación por correo para usuarios que lo soliciten y para accesos administrativos de alto privilegio.

# 4. Gestión de Sesiones (SEGURIDAD):
 Las sesiones de usuario deben expirar automáticamente después de 1 mes.

# 5. Tiempo de Respuesta (RENDIMIENTO):
 El sistema debe ser capaz de responder a las solicitudes de los usuarios en menos de 2 segundos.

# 6. Mantenibilidad del Código (MODIFICABILIDAD):
 El código del sistema debe seguir principios de diseño limpio (Clean Code). Esto incluye pruebas unitarias y de integración automatizadas.


# 7. Disponibilidad (CONFIABILIDAD):
 La plataforma debe estar disponible al menos el 100% del tiempo, con un tiempo de inactividad al año para mantenimiento.

# 8. Rendimiento de Base de Datos (RENDIMIENTO):
 La base de datos debe responder con rapidez a cualquier consulta hecha.

# 9. Escalabilidad de la base de datos (USABILIDAD):
 La base de datos debe manejar muchas consultas a la vez sin verse afectada.

# 10. Manejo de Errores (USABILIDAD):
 La plataforma debe mostrar mensajes de error amigables y comprensibles al usuario, y registrar automáticamente los errores críticos en un sistema de monitoreo.

# 11. Consumo de Recursos (RENDIMIENTO):
 La aplicación debe optimizar el uso de tiempo para minimizar el consumo de recursos en el servidor y evitar caídas de rendimiento durante picos de carga.

# 12. Implementación de la plataforma (DESPLIEGUE):
 La plataforma debe ser fácilmente desplegable en diferentes proveedores de nube sin cambios significativos en la arquitectura de la aplicación.

# 13. Rendimiento del Backend (RENDIMIENTO):
 Debe ser capaz de responder rápido a cualquier tipo de petición y sin importar el peso de esta.