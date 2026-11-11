| **Proyecto:**             | Sistema de Mesa de Servicio de TI                                                       |
| ------------------------- | --------------------------------------------------------------------------------------- |
| **Equipo de Desarrollo:** | Melquisedec Erazo, Juan C. Mejía Tangarife, Jhon A. Maya Lemos, Jean C. Cabrera Murillo |
| **Docente:**              | Sanclemente Castro Jair Enrique                                                         |
| **Institución:**          | Universidad Santiago de Cali — Facultad de Ingeniería                                   |
| **Stack y Motor DB:**     | Java SE (Swing) / MariaDB (XAMPP)                                                       |

## 1. Introducción

Este documento describe la estructura del Sistema de Gestión de Mesa de Servicio de TI. La arquitectura se plantea con un modelo de flujo —entrada, proceso y salida—, que permite recibir, gestionar y resolver los incidentes tecnológicos de forma ordenada, de acuerdo con la norma IEEE 830.

## 2. Decisión arquitectónica: monolito modular con MVC

Decidimos que el sistema funcione como un monolito: una única base de código que ejecuta todas las funciones, con un núcleo que dirige la funcionalidad. Lo elegimos porque el proyecto es una aplicación de escritorio y no tiene sentido repartirlo en varios servicios en red. Por eso la presentación y la lógica van empaquetadas en un solo ejecutable.

Es modular porque el código se organiza con el patrón Modelo-Vista-Controlador (MVC), que divide la aplicación en tres partes con una tarea cada una. Esto facilita el mantenimiento y las migraciones futuras.

## 3. Flujo operativo
El soporte funciona en tres fases. En el diagrama se ve cómo entra una solicitud, los pasos que recorre dentro del sistema y cómo sale la solución.

<img width="792" height="400" alt="image" src="https://github.com/user-attachments/assets/26d0962b-4fbf-4ace-8299-7c7f8b8e02c5" />

* **Entrada:** el usuario detecta una falla o necesita algo de TI y registra los datos iniciales: categoría, prioridad y descripción. Con eso se crea el ticket en estado NUEVO.
* **Proceso:** la Vista envía los datos al Controlador, que los valida y revisa el rol. El Modelo arma el objeto Ticket y lo guarda en MariaDB. Después los técnicos y administradores lo gestionan y lo pasan a EN PROCESO o ESCALADO.
* **Salida:** el sistema entrega la respuesta y la solución aplicada por el técnico. El ticket pasa a RESUELTO o CERRADO y los datos quedan archivados de forma permanente.

## 4. Capas del sistema (MVC)
La aplicación es un solo programa organizado en tres capas. La información viaja de la Vista al Controlador y al Modelo, y la respuesta regresa por el mismo camino.

<img width="787" height="137" alt="image" src="https://github.com/user-attachments/assets/e3d7f5aa-9256-423c-933d-6eae01cac969" />

* **Vista:** son las ventanas JFrame de Java Swing: inicio de sesión, menú de cada rol, registro de tickets, bandeja e historial. Se diseñaron primero como prototipos en Figma.
* **Controlador:** recibe lo que hace el usuario en la Vista, valida los datos y revisa el rol —administrador, técnico o usuario— al iniciar sesión. También controla los cinco estados del ticket: nuevo, en proceso, escalado, resuelto y cerrado.
* **Modelo:** son las clases Java que representan las tablas: Usuario, Rol, Categoría, EstadoTicket, Ticket e Historial. Se conectan a MariaDB por JDBC, en el puerto 3306.

## 5. Roles dentro del flujo

* **Usuario (iniciador):** detecta la falla y registra la entrada. Su participación termina cuando recibe la solución.
* **Técnico (transformador):** analiza y gestiona el ticket para convertir la falla en una solución.
* **Administrador (supervisor):** revisa el flujo con reportes y gestión de personal, y evita cuellos de botella.

## 6. Atributos de calidad

| **Req.**  | **Atributo**                  | **Cómo lo resuelve la arquitectura**                                                                                                     |
| --------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **RNF01** | Seguridad y control de acceso | El controlador revisa el rol —administrador, técnico o usuario— al iniciar sesión y solo abre las ventanas (JFrame) que le corresponden. |
| **RNF02** | Trazabilidad e integridad     | MariaDB usa claves foráneas con `ON DELETE RESTRICT` y códigos únicos que no se modifican, para conservar el historial del ticket.       |
| **RNF03** | Rendimiento                   | La aplicación reutiliza la conexión a la base de datos, usa consultas preparadas (`PreparedStatement`) y trabaja en red local.           |
| **RNF04** | Portabilidad                  | La aplicación corre sobre JRE 8 o superior, así que no depende del sistema operativo de la estación.                                     |