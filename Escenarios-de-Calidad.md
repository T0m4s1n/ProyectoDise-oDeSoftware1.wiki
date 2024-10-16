| **ID: EC001** | **Seguridad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Intento inicio sesión | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Garantizar la identidad de los usuarios que intentan ingresar al sistema | Se garantiza el 100% de las veces |

| **ID: EC002** | **Seguridad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Empresa | Transferencia de datos | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Garantizar la confidencialidad de los datos | 0% de los datos son vulnerables |

| **ID: EC003** | **Seguridad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Sistema | Intento inicio de sesión | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Envío de correo para autenticación | 100% de las veces |

| **ID: EC004** | **Seguridad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Tiempo de sesión | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| La sesión debe expirar automáticamente | Pasados 30 minutos de inactividad |

| **ID: EC005** | **Rendimiento** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Intento inicio sesión | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Garantizar que al iniciar sesión el sistema sea rápido | Menos de 2000ms |

---

| **ID: EC006** | **Modificabilidad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Programador | Codificar el proyecto | Código | Tiempo de diseño |
| **Respuesta** | **Medida de respuesta** |
| Hacer el código limpio | Que el código sea 100% clean code |

| **ID: EC007** | **Confiabilidad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Desarrolladores | Operación normal | Sistema | Operación normal |
| **Respuesta** | **Medida de respuesta** |
| La plataforma debe garantizar la disponibilidad | 100% del tiempo |

| **ID: EC008** | **Rendimiento** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Base de datos | Petición a la base de datos | Base de datos | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| La base de datos debe responder a cualquier consulta | 2000ms o menos |

| **ID: EC009** | **Usabilidad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Base de datos | Petición a la base de datos | Base de datos | Operación normal |
| **Respuesta** | **Medida de respuesta** |
| La base de datos debe manejar muchas peticiones | 100 peticiones a la vez |

| **ID: EC010** | **Usabilidad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuarios | Uso del sistema | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| El sistema debe mostrar un mensaje de error | Número de errores en el sistema |

---

| **ID: EC011** | **Rendimiento** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Uso del programa | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| La aplicación debe optimizar el uso de los recursos del sistema | Promedio de latencia < 2 segundos |

| **ID: EC012** | **Portabilidad** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Programador | Cambio de base de datos | Sistema | Migración de tecnologías |
| **Respuesta** | **Medida de respuesta** |
| La plataforma debe ser fácil de desplegar o migrar a diferentes proveedores de servicios | Cero fallos críticos durante o después del despliegue |

| **ID: EC013** | **Rendimiento** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Petición al backend | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Debe garantizar la rápida respuesta | Promedio de latencia < 1 segundo |

| **ID: EC014** | **Modificación** | **Version** |
| ------------- | ------------- | ------------- |
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Petición al backend | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Debe ser capaz de soportar cambios al código | En menos de 3 horas podemos hacer y probar los cambios, sin efectos |

