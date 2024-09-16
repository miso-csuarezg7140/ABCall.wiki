
![Vista funcional](https://github.com/user-attachments/assets/69be2f4d-d9f8-479f-a273-e92dde95c173)
###### Vista funcional (estilo microservicios) planteada y enfocada para este experimento 
***


Titulo del experimento | Evaluación de integridad y confidencialidad en la generación de reportes
-- | --
Propósito del experimento | Verificar el funcionamiento en la generación de reportería en el microservicio **Gestión de dashboard y reportería** Enfocado en la integridad de los datos generados desde el sistema comparado a los que son expuestos en un archivo (hoja de cálculo) y la confidencialidad asociada al mismo archivo generado.
Resultados esperados | Se espera que el sistema pueda consultar incidentes en menos de 2 segundos en condiciones normales y retornar hasta 1000 incidentes en menos de 5 segundos. También se espera que el uso de “caching” reduzca la latencia en la consulta de incidentes sin comprometer la integridad de los datos.
Recursos requeridos | Lenguajes de Programación:  Python para el desarrollo de microservicios y aplicaciones. Librerías:  Flask para microservicios. Flask-Caching para caching. Herramientas:  Postman Flow/JMeter para pruebas de carga y rendimiento. Postman para pruebas de API. Plataforma de Despliegue:  Docker desktop y Kubernetes para orquestación de contenedores. Base de datos:  PostgreSQL para el almacenamiento de información
Elementos de arquitectura involucrados | Componentes Involucrados: Microservicio de Gestión de Incidentes: Maneja el registro y la consulta de incidentes. Flask-Caching: Maneja el caché para almacenar temporalmente datos de consultas frecuentes y mejorar el tiempo de respuesta. API Gateway: Administra la entrada de solicitudes y las distribuye a los microservicios correspondientes. Load-Balancer: Me permite balancear la carga de procesamiento de solicitudes hacia el “backend“ de manera dinámica Puntos de Sensibilidad: Latencia: Se monitoreará la latencia en la consulta de incidentes. Se considerará un punto de sensibilidad crítico si el tiempo de respuesta supera los 5 segundos en la consulta de incidentes, especialmente bajo condiciones de alta carga. Escalabilidad: Capacidad del sistema para manejar hasta 1000 incidentes concurrentes. Se evaluará la respuesta del sistema bajo carga para asegurarse de que mantiene un rendimiento óptimo sin caídas. Integridad de Datos: Se vigilará la integridad de los datos cuando se implementa “caching”. Los datos deben permanecer consistentes y actualizados, sin servir respuestas desactualizadas a los usuarios.
Esfuerzo estimado | Duración:  Dos semanas. Distribución de Esfuerzo: Cada miembro del equipo dedicará 6 horas por semana al experimento, distribuidas entre el estudio de la tecnología, desarrollo, experimentación y documentación. Total por Integrante:  12 horas. Horas Persona Totales:  48 horas distribuidas entre los miembros del equipo.




### Hipótesis de diseño


Punto de sensibilidad 

- Consistencia de Datos:  Se debe garantizar que los datos servidos por el sistema, incluso cuando se implementa “caching”, sigan siendo consistentes y actualizados en tiempo real, especialmente en un entorno donde las operaciones de escritura pueden modificar el estado rápidamente. 
- Rendimiento bajo Carga Alta:  Evaluar cómo la arquitectura maneja la latencia y la integridad de los datos bajo cargas extremas, específicamente cuando se procesan hasta 1000 incidentes concurrentes.

Historia de arquitectura asociada 
- HA003: Consultar estado de un incidente desde la aplicación web. 
- HA004: Consultar estado de un incidente desde la aplicación móvil.

Nivel de incertidumbre 
- Alto.  Existen riesgos significativos en cuanto a la integridad de los datos y la latencia bajo condiciones de alta carga, especialmente al utilizar “caching”.


Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece)
-- | --
Microservicios | Atributos de calidad favorecidos: Escalabilidad:  Permite manejar grandes volúmenes de solicitudes distribuyendo la carga entre múltiples servicios. Mantenibilidad:  Facilita el mantenimiento y actualización de componentes específicos sin afectar el sistema completo. Atributos de calidad desfavorecidos: Facilidad de Integración:  La integración de múltiples microservicios puede ser compleja, especialmente al manejar la comunicación entre ellos. Consistencia Eventual:  El manejo independiente de datos en microservicios puede llevar a inconsistencias temporales.



Tácticas de Arquitectura asociadas al experimento | Descripción
-- | --
Expiración de caché (Cache Expiration) | Define un tiempo de vida para los datos en caché después del cual se consideran obsoletos y deben ser refrescados. Se implementa “Flask-Caching” para almacenar temporalmente datos de consultas de incidentes, mejorando el tiempo de respuesta y reduciendo la carga en los servicios de backend.
APIGateway | Usa un punto de entrada único para gestionar las solicitudes a múltiples microservicios, proporcionando funciones como balanceo de carga y autenticación
Balanceo de carga dinámico (Dynamic Load Balancing) | Ajusta dinámicamente la distribución de carga en función de métricas en tiempo real como el uso de CPU o la latencia.


![Vista de información](https://github.com/user-attachments/assets/3a7a7f7f-7baf-4e04-90b7-793b7bbd7978)
###### Vista de información (estilo microservicios) planteada y enfocada para este experimento 

![Vista de despliegue](https://github.com/user-attachments/assets/bfcd0e8e-22a5-43af-aa1c-69107ff738c6)
###### Vista de despliegue (estilo microservicios) planteado y enfocada para este experimento



### Listado de componentes (Microservicios) involucrados en el experimento


Componente | Descripción
-- | --
Gestión de Incidentes | Maneja el registro y seguimiento de incidentes registrados por los usuarios | Flask, Python, Flask-Caching




### Listado de conectores involucrados en el experimento


Conector | Comportamiento deseado en el experimento | Tecnología Asociada
-- | -- | -- |
Síncrono | Comunicación directa entre API Gateway y microservicios, asegurando rápida respuesta | HTTP, REST



Tecnología asociada con el  experimento (Desarrollo, infraestructura, almacenamiento) | Justificación
-- | --
Lenguajes de programación | Python
Plataforma de despliegue | Docker, Kubernetes
Bases de datos | PostgreSQL
Herramientas de análisis | Postman Flow y JMeter para pruebas de carga y rendimiento
Librerías | Requests Flask Marshmallow-SQLAlchemy Flask-SQLAlchemy Flask-Caching Flask-CORS Flask-RESTful
Frameworks de desarrollo | Flask

