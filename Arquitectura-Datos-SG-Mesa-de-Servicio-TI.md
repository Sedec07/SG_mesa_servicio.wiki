
| **Proyecto:**             | Sistema de Mesa de Servicio de TI                               |
| ------------------------- | --------------------------------------------------------------- |
| **Equipo de Desarrollo:** | Melquisedec Erazo, Juan C. Mejía, Jhon A. Maya, Jean C. Cabrera |
| **Institución:**          | Universidad Santiago de Cali — Facultad de Ingeniería           |
| **Stack & Motor DB:**     | MariaDB / MySQL (XAMPP)                                         |

## 1. Introducción y Objetivos de la Arquitectura

El presente documento define formalmente la estructura, diseño y persistencia de datos para el Sistema de Gestión de Mesa de Servicio de TI. La arquitectura de datos ha sido concebida bajo los principios de la norma IEEE 830 y orientada a soportar el patrón de diseño software Modelo-Vista-Controlador (MVC).

Los objetivos primarios alcanzados en el diseño de la base de datos incluyen:

1. **Integridad Referencial:** Integridad referencial estricta mediante claves foráneas y restricciones a nivel de motor.
2. **Trazabilidad Auditorizable (RNF02):** Soporte total al requerimiento RNF02, garantizando la trazabilidad histórica de los 5 estados del ticket (NUEVO, EN\_PROCESO, ESCALADO, RESUELTO, CERRADO).
3. **Mapeo Directo a Objetos Java:** Compatibilidad transparente con las entidades Java.
4. **Especificación del motor de persistencia:** Todas las tablas utilizan el motor InnoDB de MariaDB con el juego de caracteres utfmb4\_unicode\_ci. Esto asegura soporte para transacciones ACID, restricciones referenciales ON DELETE RESTRICT / SET NULL y búsqueda optimizada sobre claves primarias autonuméricas.

## 2. Modelo Entidad-Relación (MER - Lógico y Conceptual)

### 2.1 Identificación de Entidades

* **ROLES:** Catálogo maestro de niveles de acceso del sistema (ADMINISTRADOR, TECNICO, USUARIO).
* **USUARIOS:** Entidad de usuarios autenticables del sistema con credenciales y estado (ACTIVO / INACTIVO).
* **CATEGORIAS:** Clasificación temática de incidentes y solicitudes de soporte TI (Hardware, Software, Redes, Cuentas).
* **ESTADOS\_TICKET:** Catálogo maestro que representa el ciclo de vida del incidente.
* **TICKETS:** Entidad transaccional central que almacena cada solicitud o falla tecnológica reportada.
* **HISTORIAL\_TICKETS:** Bitácora de trazabilidad que audita comentarios, escalamientos y cambios de estado.

### 2.2 Diagrama de Relaciones y Cardinalidades

<img width="745" height="477" alt="image" src="https://github.com/user-attachments/assets/d4fee0fa-c21f-47ff-b59c-038418144a93" />

Descripción detallada de reglas de cardinalidad:

* **ROLES -> USUARIOS:** Un rol contiene N usuarios; todo usuario pertenece obligatoriamente a un solo rol (1:N).
* **CATEGORIAS -> TICKETS:** Una categoría engloba N tickets; cada ticket pertenece a una sola categoría (1:N).
* **USUARIOS (Solicitante) -> TICKETS:** Un usuario solicitante puede registrar N tickets; cada ticket pertenece a un único solicitante (1:N).
* **USUARIOS (Técnico) -> TICKETS:** Un técnico puede tener asignados 0 o N tickets a lo largo del tiempo (0..1:N).
* **TICKETS -> HISTORIAL\_TICKETS:** Un ticket genera N registros de trazabilidad en el historial a lo largo de su ciclo de vida (1:N).

## 3. Modelo Relacional (Esquema Físico)

| Tabla               | Campos                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles`             | `id_rol INT [PK, AUTO_INCREMENT]`, `nombre VARCHAR(50) [UNIQUE, NOT NULL]`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `estados_ticket`    | `id_estado INT [PK, AUTO_INCREMENT]`, `nombre VARCHAR(50) [UNIQUE, NOT NULL]`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `categorias`        | `id_categoria INT [PK, AUTO_INCREMENT]`, `nombre VARCHAR(100) [UNIQUE, NOT NULL]`, `descripcion TEXT`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `usuarios`          | `id_usuario INT [PK, AUTO_INCREMENT]`, `nombre VARCHAR(100) [NOT NULL]`, `correo VARCHAR(100) [UNIQUE, NOT NULL]`, `contrasena VARCHAR(255) [NOT NULL]`, `id_rol INT [FK -> roles.id_rol, NOT NULL]`, `estado ENUM('ACTIVO', 'INACTIVO') [DEFAULT 'ACTIVO']`, `tickets_asignados INT DEFAULT 0 NOT NULL`, `fecha_creacion TIMESTAMP [DEFAULT CURRENT_TIMESTAMP]`                                                                                                                                                                                                                                                                                                 |
| `tickets`           | `id_ticket INT [PK, AUTO_INCREMENT]`, `codigo_unico VARCHAR(20) [UNIQUE, NOT NULL]`, `titulo VARCHAR(150) [NOT NULL]`, `descripcion TEXT [NOT NULL]`, `prioridad ENUM('BAJA', 'MEDIA', 'ALTA', 'CRITICA') [DEFAULT 'MEDIA']`, `id_categoria INT [FK -> categorias.id_categoria, NOT NULL]`, `id_solicitante INT [FK -> usuarios.id_usuario, NOT NULL]`, `id_tecnico_asignado INT [FK -> usuarios.id_usuario, NULL]`, `id_estado INT [FK -> estados_ticket.id_estado, NOT NULL]`, `fecha_creacion TIMESTAMP [DEFAULT CURRENT_TIMESTAMP]`, `fecha_actualizacion TIMESTAMP [DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP]`, `fecha_cierre DATETIME [NULL]` |
| `historial_tickets` | `id_historial INT [PK, AUTO_INCREMENT]`, `id_ticket INT [FK -> tickets.id_ticket ON DELETE CASCADE, NOT NULL]`, `id_usuario_accion INT [FK -> usuarios.id_usuario, NOT NULL]`, `comentario TEXT [NOT NULL]`, `id_estado_anterior INT [FK -> estados_ticket.id_estado, NULL]`, `id_estado_nuevo INT [FK -> estados_ticket.id_estado, NULL]`, `fecha_registro TIMESTAMP [DEFAULT CURRENT_TIMESTAMP]`                                                                                                                                                                                                                                                               |

## 4. Diccionario de Datos Detallado

| **Tabla**          | **Campo**                 | **Tipo Dato** | **Null** | **Clave**  | **Descripción / Regla**                           |
| ------------------ | ------------------------- | ------------- | -------- | ---------- | ------------------------------------------------- |
| roles              | **id\_rol**               | INT           | NO       | **PK**     | Identificador autonumérico del rol.               |
| roles              | **nombre**                | VARCHAR(50)   | NO       | **UNIQUE** | Nombre del rol (ADMINISTRADOR, TECNICO, USUARIO). |
| usuarios           | **id\_usuario**           | INT           | NO       | **PK**     | Identificador único de usuario.                   |
| usuarios           | **correo**                | VARCHAR(100)  | NO       | **UNIQUE** | Correo institucional usado como login.            |
| usuarios           | **contrasena**            | VARCHAR(255)  | NO       | **-**      | Clave cifrada de acceso.                          |
| usuarios           | **id\_rol**               | INT           | NO       | **FK**     | Relación con la tabla roles.                      |
| usuarios           | **estado**                | ENUM          | NO       | **-**      | Estado de acceso (ACTIVO / INACTIVO).             |
| Usuarios           | **tickets\_asignados**    | INT           | YES      | **-**      | Cantidad de tickets del técnico                   |
| tickets            | **id\_ticket**            | INT           | NO       | **PK**     | Clave primaria autonumérica interna.              |
| tickets            | **codigo\_unico**         | VARCHAR(20)   | NO       | **UNIQUE** | Código visible único (ej: TCK-1001).              |
| tickets            | **titulo**                | VARCHAR(150)  | NO       | **-**      | Asunto o resumen breve del fallo.                 |
| tickets            | **prioridad**             | ENUM          | NO       | **-**      | Urgencia (BAJA, MEDIA, ALTA, CRITICA).            |
| tickets            | **id\_categoria**         | INT           | NO       | **FK**     | Categoría asignada al ticket.                     |
| tickets            | **id\_solicitante**       | INT           | NO       | **FK**     | Usuario que genera la solicitud.                  |
| tickets            | **id\_tecnico\_asignado** | INT           | YES      | **FK**     | Técnico responsable del soporte.                  |
| tickets            | **id\_estado**            | INT           | NO       | **FK**     | Estado actual del ciclo de vida.                  |
| historial\_tickets | **id\_historial**         | INT           | NO       | **PK**     | Identificador de la traza de auditoría.           |
| historial\_tickets | **id\_ticket**            | INT           | NO       | **FK**     | Ticket sobre el cual se actúa.                    |
| historial\_tickets | **comentario**            | TEXT          | NO       | **-**      | Notas del técnico o solicitante.                  |
| historial\_tickets | **id\_estado\_nuevo**     | INT           | YES      | **FK**     | Estado resultante tras la acción.                 |

## 5. Reglas de Negocio e Integridad Referencial

* **Generación Automática e Inalterable de Códigos (RNF02):** El atributo `codigo_unico` se asigna al insertar el registro y no puede ser modificado por ningún rol del sistema.
* **Acciones en Cascada y Restricciones (Foreign Keys):** Las tablas maestras (`roles`, `categorias`, `estados_ticket`) emplean ON DELETE RESTRICT para impedir la eliminación accidental de registros con tickets vigentes.
* **Trazabilidad Ininterrumpida de Escalamiento (RF07) y Cierre (RF08):** Cualquier actualización de estado o reasignación de técnico inserta automáticamente un registro de auditoría en la tabla `historial_tickets` con fecha TIMESTAMP y el ID del usuario autor de la acción.
* **Transaccionalidad en Java DAO:** Los métodos de registro completo de tickets y cambio de estado ejecutan transacciones SQL (`commit`/`rollback`) garantizando que la cabecera del ticket y la traza de historial se guarden de forma atómica.