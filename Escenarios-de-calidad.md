## Escenario de Calidad: EC001 - Seguridad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC001                                              |
| **Fuente**   | Usuario                                            |
| **Estimulo** | Intento inicio sesión                              |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Garantizar la identidad de los usuarios            |
| **Medida**   | Se garantiza el 100% de las veces                  |

---

## Escenario de Calidad: EC002 - Seguridad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC002                                              |
| **Fuente**   | Empresa                                            |
| **Estimulo** | Transferencia de datos                             |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Garantizar la confidencialidad de los datos         |
| **Medida**   | 0% de los datos son vulnerables                    |

---

## Escenario de Calidad: EC003 - Seguridad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC003                                              |
| **Fuente**   | Sistema                                            |
| **Estimulo** | Intento inicio de sesión                           |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Envío de correo para autenticación                 |
| **Medida**   | 100% de las veces                                  |

---

## Escenario de Calidad: EC004 - Seguridad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC004                                              |
| **Fuente**   | Usuario                                            |
| **Estimulo** | Tiempo de sesión                                   |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| La sesión debe expirar automáticamente             |
| **Medida**   | Pasados 30 minutos de inactividad                  |

---

## Escenario de Calidad: EC005 - Rendimiento

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC005                                              |
| **Fuente**   | Usuario                                            |
| **Estimulo** | Intento inicio sesión                              |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Garantizar que al iniciar sesión el sistema sea rápido |
| **Medida**   | Menos de 2000ms                                    |

---

## Escenario de Calidad: EC006 - Modificabilidad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC006                                              |
| **Fuente**   | Programador                                        |
| **Estimulo** | Codificar el proyecto                              |
| **Artefacto**| Código                                             |
| **Ambiente** | Tiempo de diseño                                   |
| **Respuesta**| Hacer el código limpio                             |
| **Medida**   | 100% clean code                                    |

---

## Escenario de Calidad: EC007 - Confiabilidad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC007                                              |
| **Fuente**   | Desarrolladores                                    |
| **Estimulo** | Operación normal                                   |
| **Artefacto**| Sistema                                            |
| **Ambiente** | Operación normal                                   |
| **Respuesta**| Garantizar la disponibilidad                       |
| **Medida**   | 100% del tiempo                                    |

---

## Escenario de Calidad: EC008 - Rendimiento

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC008                                              |
| **Fuente**   | Base de datos                                      |
| **Estimulo** | Petición a la base de datos                        |
| **Artefacto**| Base de datos                                      |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Responder a cualquier consulta                     |
| **Medida**   | 2000ms o menos                                     |

---

## Escenario de Calidad: EC009 - Usabilidad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC009                                              |
| **Fuente**   | Base de datos                                      |
| **Estimulo** | Petición a la base de datos                        |
| **Artefacto**| Base de datos                                      |
| **Ambiente** | Operación normal                                   |
| **Respuesta**| Manejar muchas peticiones                          |
| **Medida**   | 100 peticiones a la vez                            |

---

## Escenario de Calidad: EC010 - Usabilidad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC010                                              |
| **Fuente**   | Usuarios                                           |
| **Estimulo** | Uso del sistema                                    |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Mostrar un mensaje de error                        |
| **Medida**   | Número de errores en el sistema                    |

---

## Escenario de Calidad: EC011 - Rendimiento

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC011                                              |
| **Fuente**   | Usuario                                            |
| **Estimulo** | Uso del programa                                   |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Optimizar el uso de los recursos del sistema        |
| **Medida**   | Promedio de latencia < 2 segundos                  |

---

## Escenario de Calidad: EC012 - Portabilidad

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC012                                              |
| **Fuente**   | Programador                                        |
| **Estimulo** | Cambio de base de datos                            |
| **Artefacto**| Sistema                                            |
| **Ambiente** | Migración de tecnologías                           |
| **Respuesta**| Fácil despliegue o migración                       |
| **Medida**   | Cero fallos críticos durante o después del despliegue |

---

## Escenario de Calidad: EC013 - Rendimiento

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC013                                              |
| **Fuente**   | Usuario                                            |
| **Estimulo** | Petición al backend                                |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Garantizar rápida respuesta                        |
| **Medida**   | Promedio de latencia < 1 segundo                   |

---

## Escenario de Calidad: EC014 - Modificación

| **Campo**    | **Descripción**                                    |
| ------------ | -------------------------------------------------- |
| **ID**       | EC014                                              |
| **Fuente**   | Usuario                                            |
| **Estimulo** | Petición al backend                                |
| **Artefacto**| Sistema                                            |
| **Ambiente** | En operación normal                                |
| **Respuesta**| Soportar cambios al código                         |
| **Medida**   | En menos de 3 horas se pueden hacer y probar cambios, sin efectos negativos |
