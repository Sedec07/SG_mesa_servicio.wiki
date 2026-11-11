
| **Proyecto:**             | Sistema de Mesa de Servicio de TI                                                       |
| ------------------------- | --------------------------------------------------------------------------------------- |
| **Equipo de Desarrollo:** | Melquisedec Erazo, Juan C. Mejía Tangarife, Jhon A. Maya Lemos, Jean C. Cabrera Murillo |
| **Docente:**              | Sanclemente Castro Jair Enrique                                                         |
| **Institución:**          | Universidad Santiago de Cali — Facultad de Ingeniería                                   |
| **Stack y Motor DB:**     | Java SE (Swing) / MariaDB (XAMPP)                                                       |

## 1. INTRODUCCIÓN

la estructura conceptual y operativa del Sistema de Gestión de Mesa de Servicio de TI. Esta arquitectura aborda el sistema desde la teoría general de sistemas, en el cual se estableció un Modelo de Flujo (Entradas - Proceso - Salidas). Este enfoque permite evaluar, gestionar y resolver los incidentes tecnológicos reportados de manera estructurada y definitiva, cumpliendo a cabalidad con los requerimientos de la norma IEEE 830.

## 2. Decision Arquitectónica: MONOLITO MODULAR

Se determinó que la arquitectura del sistema va a operar bajo el modelo de arquitectura monolítica. Como establecen los principios de ingeniería de software, la arquitectura monolítica es un modelo de desarrollo en el que una única base de código ejecuta múltiples funciones, donde un núcleo dirige toda la funcionalidad.

Se eligió esta arquitectura debido a la naturaleza del proyecto (la cual es una aplicación de escritorio), en lugar de distribuir el sistema en múltiples servicios en red, el sistema empaqueta toda la capa de presentación y la lógica de enrutamiento en un único archivo ejecutable.

## 3. Flujo operativo

<img width="803" height="191" alt="image" src="https://github.com/user-attachments/assets/00b1f830-f6c3-4b16-ba97-319bb359ec46" />

El sistema transaccional del soporte opera estructurado en estas fases estructurales:

* **Entrada:** Ocurre cuando se detecta una perturbación en el entorno (como una falla técnica o requerimiento de TI), el usuario solicitante inserta los datos iniciales al sistema (categoría, prioridad y descripción detallada), lo que generara al estado NUEVO del ticket.
* **Proceso:** Es la fase de gestión operativa, los técnicos y administradores aplican la lógica de soporte, ruteo y atención. El sistema procesa estas reglas y permite la transición lineal del ticket a través de los estados de desarrollo: EN PROCESO y/o ESCALADO.
* **Salida:** Es la etapa final, el sistema emite la respuesta y la solución técnica aplicada por el técnico. El ticket transiciona a estado RESUELTO/CERRADO. En este punto la resolución ya es definitiva, el ciclo de vida de la solicitud se estabiliza y los datos quedan archivados de forma permanente.

## 4. Patrones de Diseño Arquitectónico complementarios

En este modelo de control los usuarios del sistema dejan de ser simples perfiles y actúan como componentes vivos del ciclo:

* **USUARIO:** Actúa como el _Iniciador o Sensor_. Su función es detectar las perturbaciones en su entorno (fallas) e inyectar la _Entrada_ al sistema. Su participación en el flujo termina al recibir la resolución definitiva (_Salida_) por parte del área de soporte.
* **TECNICO:** Actúa como el Transformador (Agente de Proceso). Su labor principal es analizar y gestionar el ticket para convertir las perturbaciones tecnológicas (Entradas) en soluciones operativas (Salidas) que estabilicen el entorno del usuario.
* **ADMINISTRADOR:** Actúa como el Supervisor General. Monitorea la eficiencia de todo el flujo transaccional (mediante el módulo de reportes y gestión de personal) y ajusta los recursos de TI para evitar cualquier cuello de botella en el proceso lineal, garantizando que las salidas se generen en los tiempos establecidos.

## 5. Mapeo de Atributos de Calidad

| **Requisito** | **Atributo de calidad**       | **Resolución Arquitectónica**                                                                                                                                                                                                          |
| ------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RNF01**     | Seguridad y control de acceso | Validación centralizada en la base de datos. El controlador en java evalúa el rol (admin, técnico, usuario) al iniciar sesión y restringe la instalación de las ventanas (jFrame) correspondientes para evitar accesos no autorizados. |
| **RNF02**     | Trazabilidad e integridad     | Delegado al motor de MariaDB se hará uso de claves foráneas con restricciones ON DELETE RESTRICT y generación de códigos primarios inalterables para garantizar el registro histórico del ciclo de vida del ticket.                    |
| **RNF03**     | Rendimiento                   | Uso del patrón Singleton para evitar reconexiones. Se empleará PreparedStatements en JDBC para recompilar las sentencias SQL, y la comunicación local.                                                                                 |