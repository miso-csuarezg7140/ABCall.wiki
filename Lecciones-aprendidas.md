## Lecciones aprendidas proyecto 1
### 1. Importancia de definir claramente los requisitos funcionales
Desde el comienzo, el proyecto ABCall requirió una cuidadosa identificación de los requisitos funcionales, como el registro de incidentes, la consulta de estado, y los tableros de control. Definir claramente estos requisitos desde el principio ayuda a evitar malentendidos durante el desarrollo y asegura que todos los equipos trabajen hacia un objetivo común. El uso de épicas y features facilitó este proceso.
***
### 2. Planificación adecuada de los atributos de calidad
En el proyecto, se priorizaron atributos de calidad como la seguridad, latencia, escalabilidad y confidencialidad. Aprendimos que estos atributos no solo deben ser definidos teóricamente, sino que es vital que se validen a través de experimentos de arquitectura. Esto garantiza que el sistema no solo sea funcional, sino que también cumpla con los estándares de calidad esperados bajo diferentes condiciones de carga y uso.
***
### 3. Valor del diseño de prototipos visuales antes del desarrollo
Herramientas como Figma y Uizard demostraron ser fundamentales para la creación de prototipos visuales tanto para web como para móvil. Tener un diseño visual claro y navegable antes de iniciar el desarrollo permite al equipo de desarrollo y a los stakeholders visualizar el resultado final, lo que ayuda a reducir retrabajos. Además, proporciona una guía clara sobre la estructura y flujo de las pantallas.
***
### 4. Uso efectivo de microservicios para la modularidad
La arquitectura del proyecto ABCall se basa en microservicios, lo que facilita la escalabilidad y mantenibilidad del sistema. Cada componente del sistema, como el manejo de incidentes o la generación de reportes, es independiente, lo que permite actualizar o escalar secciones específicas del sistema sin afectar a todo el conjunto. Esta lección resalta la importancia de dividir un sistema complejo en partes más manejables y modulares.
***
### 5. Integración de herramientas de IA en prototipado y diseño
El uso de IA para generar o asistir en el diseño de prototipos, como fue el caso de Uizard, ayudó a acelerar la creación de interfaces y mejorar la experiencia de usuario. Herramientas de IA no solo sugieren diseños eficientes, sino que también optimizan el tiempo de desarrollo visual, lo que nos enseñó que la automatización en las fases de diseño puede ser extremadamente útil.
***
### 6. Pruebas iterativas para la validación de experimentos
Al desarrollar los experimentos de arquitectura, aprendimos la importancia de realizar pruebas iterativas y de refinar constantemente los experimentos basados en resultados previos. Esto asegura que las hipótesis de diseño, como la escalabilidad o la seguridad en la gestión de incidentes, puedan validarse correctamente en condiciones realistas antes del despliegue en producción.
***
### 7. La flexibilidad en la configuración de la base de datos
Trabajar con PostgreSQL tanto en local como en la nube (Google Cloud Platform) nos enseñó que es fundamental tener flexibilidad en la configuración de la base de datos para poder adaptarse a diferentes entornos de desarrollo y producción. A través de esta experiencia, comprendimos que la configuración de base de datos debe permitir ser ajustada sin complicaciones, para pruebas tanto en local como en la nube.
***
### 8. Gestión adecuada de la seguridad en APIs
Uno de los aspectos clave del proyecto fue la gestión de la seguridad en la API utilizando JWT (JSON Web Token) y Control de Acceso Basado en Roles (RBAC). A través de este proceso, aprendimos que es crucial implementar estos sistemas de seguridad desde las primeras etapas de desarrollo para proteger tanto los datos del cliente como las comunicaciones en la plataforma.
***
### 9. Importancia de la documentación clara y continua
Mantener una documentación clara, como se hizo con el README.md y los archivos de configuración, fue crucial para asegurar que todos los miembros del equipo estuvieran alineados y pudieran configurar fácilmente el proyecto. Esto también es vital para el éxito de la colaboración en un proyecto a largo plazo, ya que facilita la incorporación de nuevos colaboradores.
***
### 10. Resolución rápida de incompatibilidades y errores
Durante el desarrollo, surgieron errores relacionados con dependencias y configuraciones en Flask, SQLAlchemy y PostgreSQL. Aprendimos que la resolución rápida de incompatibilidades es esencial para evitar bloqueos en el desarrollo. Usar logs, realizar debugging, y ajustar versiones de librerías permitió resolver estos problemas eficazmente.
***
### 11. Priorización de historias de usuario y arquitectura
Priorizamos las historias de usuario que aportaban mayor valor, como el registro de incidentes y la consulta de tableros de control, lo que permitió un desarrollo focalizado en las necesidades más críticas del negocio. Aprendimos que esta estrategia permite obtener un MVP funcional rápidamente, sobre el cual se pueden añadir nuevas características de menor prioridad.
***
### 12. Colaboración en tiempo real y revisión de trabajo
Usar herramientas colaborativas como Uizard, Jira, Git y GitHub facilitó la comunicación entre los miembros del equipo. La colaboración en tiempo real, especialmente para prototipos y revisiones de código, mejoró la eficiencia y redujo errores al mantener a todos sincronizados con el progreso del proyecto.