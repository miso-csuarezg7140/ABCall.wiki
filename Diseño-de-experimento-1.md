## Propuesta # 1 de experimento de arquitectura para ABCall: 
### 1. Título del experimento: 
Validación de la seguridad y la confidencialidad en la gestión de datos de incidentes en ABCall

----

### 2. Propósito del experimento:
El propósito de este experimento es validar las tácticas de arquitectura relacionadas con la seguridad y confidencialidad de los datos en el sistema de gestión de incidentes de ABCall. Se busca comprobar que el diseño propuesto puede proteger adecuadamente la información sensible de los usuarios, asegurando que solo los roles autorizados pueden acceder y manipular datos críticos, y que la información se transmite de manera segura y encriptada.

----

### 3. Resultados esperados:
* Validación de que el sistema protege los datos sensibles durante su transmisión y almacenamiento.
* Comprobación de que solo los usuarios autorizados pueden acceder a la información confidencial.
* Verificación de que los datos de incidentes y reportes no son alterados ni interceptados durante su transferencia entre componentes del sistema.

----

### 4. Recursos requeridos:
#### 4.1 Elementos de software:
* Python 3.8 o superior: Lenguaje de programación principal para el backend.
* Flask Framework: Micro framework web para manejar las solicitudes HTTP en el backend.
* SQLAlchemy: ORM para la interacción con la base de datos PostgreSQL.
* PostgreSQL: Motor de base de datos para almacenar y gestionar los datos de la aplicación.
* Angular: Framework para desarrollar la interfaz de usuario (frontend) de la plataforma web, facilitando la interacción con los usuarios y la visualización de tableros de control e indicadores.
* Kotlin: Lenguaje de programación para el desarrollo de la aplicación móvil en Android.

#### 4.2 Elementos de cloud computing:
* Google Cloud Platform (GCP): Nube pública utilizada para el despliegue de la infraestructura computacional, incluyendo servicios de backend, bases de datos y frontend.
* Docker: Sistema operativo para contenedores, que facilita el empaquetado, despliegue y escalabilidad de las aplicaciones en la nube.

----

### 5. Elementos de arquitectura involucrados:
|Elementos de arquitectura | Punto de sensibilidad |
|------------------------- | --------------------- |
|Microservicio de Gestión de Incidentes | Seguridad en el acceso y manipulación de datos sensibles |
|API Gateway | Encriptación de datos en tránsito|
|Base de Datos PostgreSQL | Confidencialidad y encriptación de datos en reposo |
|Autenticación y Autorización | Control de acceso basado en roles (RBAC) |

----

### 6. Esfuerzo estimado en horas (Distribución de actividades):
* Diseño y configuración del experimento: 8 horas
* Implementación de medidas de seguridad (Cifrado, RBAC): 12 horas
* Despliegue en Google Cloud Platform: 8 horas
* Ejecución del experimento: 8 horas
* Análisis de resultados y documentación: 8 horas

**Total:** 44 horas

----

### 7. Hipótesis de diseño:
| Punto de sensibilidad | Historia de arquitectura asociada | Nivel de incertidumbre |
| -- | -- | -- |
| Seguridad en el acceso y manipulación de datos | HA010, HA011, HA012 | Medio |
| Confidencialidad de datos en tránsito y en reposo | HA013, HA014, HA015 | Alto |

----

### 8. Estilos de arquitectura asociados al experimento:
El experimento utiliza un estilo de arquitectura orientado a servicios con un fuerte enfoque en la seguridad en capas. Este enfoque es ideal para proteger la información sensible a través de múltiples niveles de defensa, asegurando que tanto la transmisión como el almacenamiento de datos se realicen de manera segura.

----

### 9. Análisis del estilo seleccionado:
| Atributos de calidad favorecidos | Atributos de calidad desfavorecidos |
| -- | -- |
| Seguridad <br> Confidencialidad <br> Integridad | Complejidad de implementación <br> Latencia (debido al cifrado y control de acceso) |

----

### 10. Tácticas de arquitectura asociadas al experimento:
| Táctica de Arquitectura | Descripción |
| -- | -- |
| Encriptación de datos en tránsito y reposo | Cifra los datos tanto cuando se están moviendo entre componentes como cuando están almacenados. |
| Control de Acceso Basado en Roles (RBAC) | Implementa controles estrictos de acceso que permiten solo a los usuarios autorizados acceder y manipular datos. |
| Autenticación Multifactor (MFA) | Agrega una capa adicional de seguridad al requerir más de un método de autenticación para acceder al sistema. |
| Auditoría de seguridad | Registra todas las acciones realizadas en el sistema para detectar y responder a posibles incidentes de seguridad. |

----

### 11. Listado de componentes (Microservicios) involucrados en el experimento:
| Microservicio | Propósito y comportamiento esperado | Tecnología asociada |
| -- | -- | -- |
| Gestor de Incidentes | Gestionar el registro y actualización de incidentes con medidas de seguridad reforzadas. | Flask <br> SQLAlchemy <br> PostgreSQL |
| Autenticación y Autorización | Controlar el acceso de los usuarios a las funciones y datos del sistema. | Flask <br> Google Cloud IAM |
| API Gateway | Gestionar y asegurar las solicitudes entre los microservicios con encriptación de extremo a extremo. | Flask <br> Google Cloud Security |

----

### 12. Listado de conectores involucrados en el experimento:
| Conector | Comportamiento deseado en el experimento | Tecnología asociada |
| -- | -- | -- |
| API REST | Asegurar la comunicación entre microservicios utilizando HTTPS con TLS para encriptar los datos en tránsito. | Flask <br> Google Cloud Security |
| Secure Database Connector (ORM) | Asegurar la conexión a la base de datos con cifrado de datos en reposo. | SQLAlchemy <br> PostgreSQL |
| Mensaje en Cola | Implementar colas seguras para la comunicación asincrónica entre microservicios. | Google Pub/Sub |

----

### 13. Tecnología asociada con el experimento:
| Tecnología asociada con el experimento | Descripción |
| -- | -- |
| Python 3.8+ | Lenguaje principal para desarrollar los microservicios del backend. |
| Flask Framework | Framework ligero para construir APIs RESTful que gestionan los incidentes con medidas de seguridad. |
| SQLAlchemy | ORM utilizado para la interacción segura con la base de datos PostgreSQL. |
| PostgreSQL | Base de datos SQL configurada para cifrado de datos en reposo. |
| Angular | Framework para desarrollar la interfaz de usuario (frontend) de la plataforma web. |
| Google Cloud Platform (GCP) | Plataforma en la nube utilizada para el despliegue y seguridad de la infraestructura del proyecto. |
| Docker | Contenedores para garantizar que los microservicios se ejecuten en entornos consistentes y aislados. |

----

### 14. Distribución de actividades por integrante:
| Integrante | Actividad | Esfuerzo Asociado (Horas) |
| -- | -- | -- |
| Desarrollador Backend | Implementación de medidas de seguridad en el Gestor de Incidentes y Autenticación | 16 horas |
| Ingeniero DevOps | Despliegue seguro en Google Cloud Platform <br> Configuración de Docker <br> Medidas de seguridad en GCP | 14 horas |
| Especialista en Seguridad | Implementación de encriptación <br> Control de Acceso Basado en Roles - RBAC <br> Auditoría de seguridad | 16 horas |
| Analista QA | Ejecución de pruebas de seguridad <br> validación de resultados <br> reporte de incidentes de seguridad | 8 horas |
| Arquitecto de Soluciones | Diseño de arquitectura de seguridad <br> Supervisión general del experimento | 8 horas |
