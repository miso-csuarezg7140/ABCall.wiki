
![Vista funcional](https://github.com/user-attachments/assets/69be2f4d-d9f8-479f-a273-e92dde95c173)
###### Vista funcional (estilo microservicios) planteada y enfocada para este experimento 
***


Titulo del experimento | Evaluación de integridad y confidencialidad en la generación de reportes
-- | --
Propósito del experimento | Verificar el funcionamiento en la generación de reportería en el microservicio **Gestión de dashboard y reportería** Enfocado en la integridad de los datos generados desde el sistema comparado a los que son expuestos en un archivo (hoja de cálculo) y la confidencialidad asociada al mismo archivo generado.
Resultados esperados | Se espera que el sistema generé un reporte en formato de hoja de cálculo con la información solicitada, esta debe coincidir con la consultada en la base de datos. El archivo debe estar en una carpeta comprimida con una contraseña y solo el usuario que solicito el reporte sea quien conozca la clave para descomprimir la carpeta.
Recursos requeridos | **Lenguajes de Programación:** Python para el desarrollo de microservicios y aplicaciones. 
**Librerías:** • Flask para microservicios. • Openpyxl para la generación de hojas de cálculo. • Pyzipper para la generación de carpetas comprimidas. **Herramientas:** Postman Collection para pruebas de API. **Plataforma de Despliegue:** Docker y Cloud Run.
Elementos de arquitectura involucrados | **Componentes Involucrados:**
• **Microservicio de Gestión de dashboard y reportería:** Maneja el registro y la consulta de incidentes.
o Uso de **Openpyxl** para la generación de hojas de cálculo y **Pyzipper** para la generación de carpetas comprimidas.
• **API Gateway:** Administra la entrada de solicitudes y las distribuye a los microservicios correspondientes.
o **Load-Balancer:** Me permite balancear la carga de procesamiento de solicitudes hacia el “backend“ de manera dinámica **Puntos de Sensibilidad:**
• **Integridad de Datos:** Se evaluará la integridad de los datos al generar las hojas de cálculo. Los datos deben permanecer consistentes con respecto a los que se encuentran en la base de datos.
• **Confidencialidad:** Se evaluará que únicamente el cliente con la contraseña puede descomprimir la carpeta para acceder a la hoja de cálculo.
Esfuerzo estimado | • **Duración:** Dos semanas.
• **Distribución de Esfuerzo:** Cada miembro del equipo dedicará 12 horas por semana al experimento, distribuidas entre el estudio de la tecnología, desarrollo, experimentación y documentación.
• **Total por Integrante:** 24 horas.
• **Horas Persona Totales:** 48 horas distribuidas entre los miembros del equipo.



### Hipótesis de diseño


Punto de sensibilidad 

• **Integridad de Datos:** Se evaluará la integridad de los datos al generar las hojas de cálculo. Los datos deben permanecer consistentes con respecto a los que se encuentran en la base de datos.
• **Confidencialidad:** Se evaluará que únicamente el cliente con la contraseña puede descomprimir la carpeta para acceder a la hoja de cálculo.

Historia de arquitectura asociada 
- **HA016:** Consulta de reportes desde la aplicación Web.

Nivel de incertidumbre 
- **Alto.** *Existen riesgos significativos en cuanto a la integridad de los datos dado que se desconoce la funcionalidad y las limitantes de las librerías escogidas.*


Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece)
-- | --
Microservicios | • **Atributos de calidad favorecidos:**
o **Escalabilidad:** Permite manejar grandes volúmenes de solicitudes distribuyendo la carga entre múltiples servicios.
o **Mantenibilidad:** Facilita el mantenimiento y actualización de componentes específicos sin afectar el sistema completo.
• **Atributos de calidad desfavorecidos:**
o **Facilidad de Integración:** La integración de múltiples microservicios puede ser compleja, especialmente al manejar la comunicación entre ellos.
o **Consistencia Eventual:** El manejo independiente de datos en microservicios puede llevar a inconsistencias temporales.



Tácticas de Arquitectura asociadas al experimento | Descripción
-- | --
APIGateway | Usa un punto de entrada único para gestionar las solicitudes a múltiples microservicios, proporcionando funciones como balanceo de carga y autenticación
Balanceo de carga dinámico (Dynamic Load Balancing) | Ajusta dinámicamente la distribución de carga en función de métricas en tiempo real como el uso de CPU o la latencia.

### Listado de componentes (Microservicios) involucrados en el experimento


Componente | Descripción
-- | --
Gestión de dashboards y reportería | Maneja el registro y la consulta de incidentes. | Flask, Python, Openpyxl y Pyzipper




### Listado de conectores involucrados en el experimento


**Conector** | **Comportamiento deseado en el experimento** | **Tecnología Asociada**
-- | -- | -- |
Síncrono | Comunicación directa entre API Gateway y microservicios, asegurando rápida respuesta | HTTP, REST



Tecnología asociada con el  experimento (Desarrollo, infraestructura, almacenamiento) | Justificación
-- | --
Lenguajes de programación | Python
Plataforma de despliegue | Docker, Kubernetes
Herramientas de análisis | Postman Collection para pruebas de API
Librerías | Usado como framework del microservicio: Flask, Python, Openpyxl y Pyzipper
Frameworks de desarrollo | Flask

