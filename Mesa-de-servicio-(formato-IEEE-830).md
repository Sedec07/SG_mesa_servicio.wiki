# Gestion de Mesa de Servicio de TI

| **Proyecto:**             | Sistema de Mesa de Servicio de TI                                                       |
| ------------------------- | --------------------------------------------------------------------------------------- |
| **Equipo de Desarrollo:** | Melquisedec Erazo, Juan C. Mejía Tangarife, Jhon A. Maya Lemos, Jean C. Cabrera Murillo |
| **Docente:**              | Sanclemente Castro Jair Enrique                                                         |
| **Institución:**          | Universidad Santiago de Cali — Facultad de Ingeniería                                   |
| **Stack y Motor DB:**     | Java SE (Swing) / MariaDB (XAMPP)                                                       |
# 1 INTRODUCCION
Hoy muchas empresas atienden el soporte por correos sueltos, mensajes o llamadas. Se pierde información, no se sabe cuánto tarda cada respuesta y no hay claridad en las prioridades.
## 1.1 Propósito
Desarrollar una aplicación de escritorio en Java conectada a MariaDB para gestionar, categorizar, dar seguimiento, escalar y resolver tickets e incidentes tecnológicos, con control de acceso por roles y trazabilidad de los estados de cada solicitud.
## 1.2 Alcance
El sistema abarca la gestión integral del ciclo de vida de los tickets de soporte técnico dentro de las organizaciones, esta permite el control de acceso basado en tres roles (usuario, administrador y técnico) y la transición controlada entre cinco estados del ticket, para garantizar el 100% de trazabilidad y asignación de responsables contando con un módulo de reporte.
## 1.3 Personas involucradas
| Nombre                | Melquisedec Erazo                                    |
| --------------------- | ---------------------------------------------------- |
| Rol                   | Líder y Desarrollador                                |
| Responsabilidad       | Dirección del proyecto y programación del software   |
| Información contacto  | melquisedec.erazo00@usc.edu.co                       |
| Categoría profesional | Estudiante de T.desarrollo de informacion y software |

| Nombre                | Juan Camilo Mejía Tangarife                                                           |
| --------------------- | ------------------------------------------------------------------------------------- |
| Rol                   | Tester                                                                                |
| Responsabilidad       | Ejecución de pruebas unitarias del sistema y verificación del correcto funcionamiento |
| Información contacto  | juan.mejia12@usc.edu.co                                                               |
| Categoría profesional | Estudiante de T.desarrollo de información y software                                  |

| Nombre                | Jhon Alexander Maya Lemos                            |
| --------------------- | ---------------------------------------------------- |
| Rol                   | Diseñador                                            |
| Responsabilidad       | Diseño de interfaz y modelado                        |
| Información contacto  | jhon.maya00@usc.edu.co                               |
| Categoría profesional | Estudiante de T.desarrollo de información y software |

| Nombre                | Jean Carlos Cabrera Murillo                          |
| --------------------- | ---------------------------------------------------- |
| Rol                   | Analista                                             |
| Responsabilidad       | Levantamiento y documentación                        |
| Información contacto  | Jean.cabrera00@usc.edu.co                            |
| Categoría profesional | Estudiante de T.desarrollo de informacion y software |

## 1.4 Definiciones, acrónimos y abreviaturas

| Nombre  | Descripción                                                                |
| ------- | -------------------------------------------------------------------------- |
| Usuario | Persona que usara el sistema para gestionar procesos o solicitar soportes. |
| ERS     | Especificación de requisito software                                       |
| RF      | Requerimiento funcional                                                    |
| RNF     | Requerimiento no funcional                                                 |
| UML     | Lenguaje unificado modelado (Unified modeling language)                    |
| CU      | Caso de uso                                                                |
| ITIL    | Biblioteca de infraestructura de tecnologias de la informacion             |
| MVC     | Modelo vista controlador                                                   |

## 1.5 Referencias

| Titulo del documento                     | Referencia                    |
| ---------------------------------------- | ----------------------------- |
| Standard IEEE 830                        | IEEE                          |
| Diagrama para el caso de uso del sistema | Modelo de ingeniería TechCity |
| Marco de trabajo ITIL v4                 | Axelos                        |

## 1.6 Resumen

Este documento se compone de 4 secciones: La sección 1 la cual define la introducción y el contexto, la sección 2 la cual detalla la descripción general, usuarios y sus restricciones, la sección 3 la cual establece los requisitos específicos organizados por el rol de usuario y la sección 4 la cual contiene los apéndices de costos y flujo de datos.

# 2 DESCRIPCION GENERAL
## 2.1 perspectiva del producto

Es un software independiente de escritorio el cual esta desarrollado en java bajo la arquitectura de: Modelo, Vista y Controlador, el cual estará conectado a un sistema de gestión de base de datos relacional MariaDB el cual será alojado mediante XAMPP.

## 2.2 Funcionalidad del producto
<img width="901" height="829" alt="image" src="https://github.com/user-attachments/assets/bda61ee9-6997-4c7f-a654-120afc4aef3b" />

## 2.3 Características de los usuarios

| Tipo de usuario | Usuario                                                                                                   |
| --------------- | --------------------------------------------------------------------------------------------------------- |
| Formación       | N/A                                                                                                       |
| Actividades     | Iniciar sesión, registrar requerimientos (crear ticket), consultar el estado y realizar cierre del ticket |

| Tipo de usuario | Técnico                                                                                                                 |
| --------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Formación       | T.desarrollo de información y software                                                                                  |
| Actividades     | Iniciar sesión, consultar y atender solicitudes (visualizar tickets) y escalar tickets a niveles superiores de soporte. |

| Tipo de usuario | Administrador                                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Formación       | T.desarrollo de información y software                                                                                   |
| Actividades     | Gestionar cuentas (crear y actualizar usuarios), generar reportes de tickets, iniciar sesión crear y visualizar tickets. |

## 2.4 Restricciones

* Lenguaje y entorno: Su desarrollo será en Java SE con Netbeans IDE.
* Base de Datos: el Sistema será MariaDB el cual será administrado mediante el servidor XAMPP.
* Presupuesto: Se estima que el total seria $5.125.000 COP.
* Tiempo de ejecución: Su plazo de desarrollo constara de 8 a 10 semanas (utilizando la metodología de cascada).
* Seguridad: Autenticación local mediante usuario y contraseña cifrada.

## 2.5 Suposiciones Y Dependencias

Se asumirá que los equipos de los clientes cuentan con JRE (Java Runtime Environment) version 8 o superior instalado y que el servidor local de MariaDB se mantendrá en disponibilidad con la conexión mediante a la red local.

## 2.6 Requisitos futuros

Para siguientes etapas se contemplaría la incorporación de un módulo de notificaciones automáticas que envíen alertas mediante el correo al registrar, escalar o finalizar tickets, asi mismo se prevee la migración o una extensión de la interfaz grafica actual hacia un entorno web la cual permitiría acceder desde cualquier dispositivo manteniendo la misma base de datos.

# 3 REQUISITOS ESPECIFICOS
## Requerimientos Funcionales

#### RF01: Login

| Campo                           | Descripción                                                                                                                                                     |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificación De Requerimiento | RF01                                                                                                                                                            |
| Nombre del requerimiento        | Login                                                                                                                                                           |
| Características                 | Los usuarios deben identificarse para acceder a las funcionalidades del sistema                                                                                 |
| Descripción del requerimiento   | El sistema solicitara sus credenciales como correo/usuario y contraseña, al ser validadas habilitara las vistas según el rol (usuario, técnico, administrador). |
| Requerimientos NO funcionales   | RNF01RNF03                                                                                                                                                      |
| Prioridad del requerimiento     | Alta                                                                                                                                                            |

#### RF02: Gestionar usuario

| Campo                           | Descripción                                                                                                                                                                   |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificación De Requerimiento | RF02                                                                                                                                                                          |
| Nombre del requerimiento        | Gestionar usuario                                                                                                                                                             |
| Características                 |                                                                                                                                                                               |
| Descripción del requerimiento   | El sistema mostrara al administrador una tabla de control con todos los usuarios registrados en la base de datos permitiendole visualizar su ID, nombre, correo, rol, estado. |
| Requerimientos NO funcionales   | RNF01RNF02                                                                                                                                                                    |
| Prioridad del requerimiento     | Alta                                                                                                                                                                          |

#### RF03: Crear usuario

| Campo                           | Descripción                                                                                                                   |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Identificación De Requerimiento | RF03                                                                                                                          |
| Nombre del requerimiento        | Crear usuario.                                                                                                                |
| Características                 | El administrador podrá registrar nuevos usuarios en la plataforma.                                                            |
| Descripción del requerimiento   | El sistema permitirá ingresar datos generales (nombre, correo, rol y contraseña) para dar de alta una nueva cuenta en MariaDB |
| Requerimientos NO funcionales   | RNF01RNF02                                                                                                                    |
| Prioridad del requerimiento     | Alta                                                                                                                          |

#### RF04: Actualizar usuario

| Campo                           | Descripción                                                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Identificación De Requerimiento | RF04                                                                                                          |
| Nombre del requerimiento        | Actualizar usuario.                                                                                           |
| Características                 | El administrador podrá editar la información o cambiar el estado de los usuarios existentes                   |
| Descripción del requerimiento   | El sistema podrá modificar los datos almacenados de un usuario especifico previa búsqueda en la base de datos |
| Requerimientos NO funcionales   | RNF01RNF02                                                                                                    |
| Prioridad del requerimiento     | Media                                                                                                         |

#### RF05: Reporte de tickets

| Campo                           | Descripción                                                                                                 |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Identificación De Requerimiento | RF05                                                                                                        |
| Nombre del requerimiento        | Reporte de tickets                                                                                          |
| Características                 | El administrador podrá consultar reportes consolidados del soporte de TI.                                   |
| Descripción del requerimiento   | El sistema generara reportes sobre los tickets atendidos, sus estados, prioridades y tiempos de respuestas. |
| Requerimientos NO funcionales   | RNF02RNF03                                                                                                  |
| Prioridad del requerimiento     | Media                                                                                                       |

#### RF06: Crear ticket

| Campo                           | Descripción                                                                                                                                                                         |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificación De Requerimiento | RF06                                                                                                                                                                                |
| Nombre del requerimiento        | Crear ticket                                                                                                                                                                        |
| Características                 | Registro de nuevos incidentes o solicitudes tecnológicas por parte de los usuarios o por parte de los administradores                                                               |
| Descripción del requerimiento   | El sistema permitirá ingresar la descripción, categoría y prioridad de la solicitud, asignando un código único e invocando de forma obligatoria la visualización del ticket creado. |
| Requerimientos NO funcionales   | RNF02RNF03                                                                                                                                                                          |
| Prioridad del requerimiento     | Alta                                                                                                                                                                                |

#### RF07: Visualizar ticket

| Campo                           | Descripción                                                                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Identificación De Requerimiento | RF07                                                                                                                           |
| Nombre del requerimiento        | Visualizar ticket.                                                                                                             |
| Características                 | Permite consultar la información detallada y la trazabilidad de los casos que hayan sido registrados.                          |
| Descripción del requerimiento   | El sistema mostrara los datos completos del ticket (el código, solicitante, fecha, estado, tecnico responsable y comentarios). |
| Requerimientos NO funcionales   | RNF02RNF03                                                                                                                     |
| Prioridad del requerimiento     | Alta                                                                                                                           |

#### RF08: Escalar ticket

| Campo                           | Descripción                                                                                                            |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Identificación De Requerimiento | RF08                                                                                                                   |
| Nombre del requerimiento        | Escalar ticket.                                                                                                        |
| Características                 | Permite al perfil técnico reasignar o elevar el nivel de atención de una solicitud.                                    |
| Descripción del requerimiento   | El sistema actualizara la ruta de escalamiento del ticket cuando la solución requiera algún nivel de soporte superior. |
| Requerimientos NO funcionales   | RNF01RNF02                                                                                                             |
| Prioridad del requerimiento     | Alta                                                                                                                   |

#### RF09: Cierre ticket

| Campo                           | Descripción                                                                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificación De Requerimiento | RF09                                                                                                                                             |
| Nombre del requerimiento        | Cierre ticket.                                                                                                                                   |
| Características                 | Finalizar la forma del ciclo de vida del ticket.                                                                                                 |
| Descripción del requerimiento   | El usuario puede confirmar la solución recibida y cambiar el estado del ticket a “cerrado” quedando registrado en la trazabilidad en el sistema. |
| Requerimientos NO funcionales   | RNF02RNF03                                                                                                                                       |
| Prioridad del requerimiento     | Alta                                                                                                                                             |

### Requerimientos NO funcionales

#### RNF01: Seguridad en la autenticación y control de acceso

| Campo                            | Descripción                                                                                                                                                              |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificación del requerimiento | RNF01                                                                                                                                                                    |
| Nombre del requerimiento         | Seguridad en la autenticación y control de acceso                                                                                                                        |
| Descripción del requerimiento    | El sistema debe validar las credenciales del usuario con contraseñas y restringir funcionalidades de la interfaz según el rol asignado (usuario, técnico, administrador) |
| Prioridad del requerimiento      | Alta                                                                                                                                                                     |

#### RNF02: Trazabilidad e integridad de datos

| Campo                            | Descripción                                                                                                                                                                                  |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificación del requerimiento | RNF02                                                                                                                                                                                        |
| Nombre del requerimiento         | Trazabilidad e integridad de datos                                                                                                                                                           |
| Descripción del requerimiento    | Cada ticket registrado deberá generar un código único autoincrementar y que no se pueda alterar para así garantizar la persistencia y la integridad referencial de la información en MariaDB |
| Prioridad del requerimiento      | Alta                                                                                                                                                                                         |

#### RNF03: Rendimiento y tiempo de respuesta

| Campo                            | Descripción                                                                                                                    |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Identificación del requerimiento | RNF03                                                                                                                          |
| Nombre del requerimiento         | Rendimiento y tiempo de respuesta                                                                                              |
| Descripción del requerimiento    | La ejecución de consultas a la base de datos debe completarse en un tiempo promedio que sea menor a 3 segundos en la red local |
| Prioridad del requerimiento      | Media                                                                                                                          |

## 3.1 Interfaces Externas

Interfaz de usuario(UI): Sera diseñada de forma previa en Figma y programada en Java Swing, esta deberá ser accesible y navegable mediante el teclado y el raton, también estará compuesta por los siguientes componentes:

* Pantalla de autenticación (el login): Un formulario con los campos de usuario, contraseña y botón de ingreso para poder validar las credenciales.
* Menú principal: Un menú adaptativo según el rol que se detecte (ya sea usuario, técnico o administrador).
* Usuario: Podrá Crear tickets, consultar y hacer el cierre.
* Técnico: Tendrá acceso a la bandeja de los tickets asignados, podrá visualizarlos y los podrá escalar.
* Administrador: Este tiene acceso completo incluyendo a la gestión de usuario y reportes.
* Formulario de registro y actualización de usuarios: Modelo exclusivo del administrador con campos de entrada para datos personales, rol y estado.
* Formulario para la creación de tickets: Permitirá seleccionar las categorías, nivel de prioridad y detalles de la solicitud.
* Vista detallada del ticket: Mostrara el historial, los datos generales, responsable y estado en el que se encuentra el ticket.
* Módulo de reportes: Se usará Panel con filtros y consolidados de metricas de la mesa de servicio.

## 3.1.2 Interfaz de software

El sistema se conectara a la base de datos relacional MariaDB y sera gestionada en XAMPP a través del java database connectivity (JDBC). se tendra una separacion estricta entre las vistas Swing (Vista), las clases de controlador java (controlador) y las entidades (DAO) de persistencia a mariaDB (Modelo).

## 3.1.3 Interfaz de comunicación

La aplicación cliente en java interactuara con el motor MariaDB de forma local a través del puerto estandar 3306.

## 3.2 Requisitos Funcionales
### 3.2.1 Requisito funcional 1

* Autenticación (login): Permitir el ingreso al sistema según su rol de usuario.
* El sistema permitirá al usuario (Administrador, técnico, solicitante) autenticarse mediante sus credenciales habilitando sus permisos correspondientes.

### 3.2.2 Requisito funcional 2

* Crear usuario: Permitirá la creación de nuevas cuentas en el sistema.
* El admin podrá registrar nuevos usuarios ingresando datos como su nombre, correo, rol y contraseña para darle acceso a la plataforma.

### 
* Actualizar usuario: Permitir la modificación de información a usuario ya existentes.
* El administrador puede actualizar los datos personales, cambiar el rol o su estado (si están activos o inactivos) de los usuarios que estén registrados.

### 3.2.4 Requisito funcional 4

* Reporte tickets: Generación de metricas e indicadores de gestión.
* El administrador puede consultar los reportes consolidados del rendimiento del servicio, la cantidad de tickets atendidos, prioridades y tiempos de respuestas.

### 3.2.5 Requisito funcional 5

* Crear ticket: Registro formal de requerimientos o incidentes TI.
* El usuario (puede ser el solicitante o el administrador) podrá registrar un ticket detallando la categoría, prioridad y la descripción del problema.

###  3.2.6 Requisito funcional 6

* Visualizar ticket: Consulta detallada de la información y estado de las solicitudes.
* El sistema permite consultar el código único, su estado actual, historial de atención, el solicitante y el técnico asignado al ticket.

### 3.2.7 Requisito funcional 7

* Escalar ticket: Derivación de solicitudes a niveles superiores de atención.
* El técnico puede escalar un caso que no haya sido resuelto a otro especialista de soporte superior cuando la complejidad de x falla lo requiera.

###  3.2.8 Requisito funcional 8

* Cierre ticket: La solicitud ya fue atendida y se realiza el cierre formal del ticket.
* El usuario solicitante puede validar la solución que se le dio y cambiar el estado del ticket a “cerrado”, así finalizando el ciclo de vida de ese caso.
## 3.3 Requisitos no funcionales

### 3.3.1 Requisitos de rendimiento

* Garantizar que las consultas a la base de datos e inserción de tickets no afecten el desempeño del sistema ni se generen tiempos de respuestas muy largos.

### 3.3.2 Seguridad

* Garantizar la confiabilidad y control de acceso mediante contraseñas cifradas y autenticación por roles.
* Garantizar la seguridad del sistema con respecto a los datos e historiales de los tickets manejados en la base de datos.
* Restringir el acceso a los módulos de administración y reportes únicamente al personal autorizado. 
## 4 APENDICE

### Apendice A: Análisis de costes y presupuestos

| Rol                                                        | Valor (COP) | % del total |
| ---------------------------------------------------------- | ----------: | ----------: |
| Desarrollador                                              |  $2.100.000 |         41% |
| Analista de sistemas                                       |  $1.250.000 |         24% |
| Diseñador                                                  |  $1.100.000 |         21% |
| Tester                                                     |    $675.000 |         13% |
| Total mano de obra                                         |  $5.125.000 |        100% |
| Infraestructura software (Netbeans, XAMPP, MariaDB, Figma) |          0% |          0% |
