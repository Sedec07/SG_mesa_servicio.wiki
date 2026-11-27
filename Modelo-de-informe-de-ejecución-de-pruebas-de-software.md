# Informe de Ejecución de Pruebas de Software

* **Proyecto / Requerimiento:** SG-TICKETS - Sistema de Gestión de Mesa de Servicio de TI
* **Fecha del informe:** 2026-11-26

---

## 1. Resumen de Planificación y Avance

| Métrica | Valor |
| :--- | :--- |
| **Fecha comienzo planificada** | 2026-11-09 |
| **Fecha de finalización planificada** | 2026-11-20 |
| **Fecha fin pronóstico** | 2026-11-20 |
| **Casos de prueba (Total)** | 25 |
| **Casos planificados** | 25 |
| **Casos exitosos** | 25 |
| **% Avance planificado** | 100% |
| **% Avance real** | 100% |
| **% Desviación** | 0% |
| **Días de desviación** | 0 |
| **Casos con incidencia** | 3 |
| **% Casos con incidencias** | 12% |

---

## 2. Situación Actual y Resultados de la Jornada

### Situación de Casos de Prueba
| Exitosos | Con defectos | Bloqueados | Diferidos | Pendientes |
| :---: | :---: | :---: | :---: | :---: |
| **25** | 0 | 0 | 0 | 0 |

### Situación de Defectos
| Reportados | En análisis | Descartados | En proceso | Corregidos |
| :---: | :---: | :---: | :---: | :---: |
| **4** | 0 | 0 | 0 | **4** |

### Resultados de la Jornada
| Casos del día | Meta diaria |
| :---: | :---: |
| **5** | 2.5 |

---

## 3. Puntos de Atención y Observaciones

**Informe al 26-11-2026.**  
**Alcance:** Pruebas automatizadas con JUnit 4 (NetBeans): unitarias sobre `CtrlLogin`, `CtrlUsuario` y `CtrlTicket` con DAO simulados; de integración con MariaDB real sobre `UsuarioDAO` y `TicketDAO`; de rendimiento del login y de la creación de tickets; de seguridad del login; y de estrés de lectura. `CP023` se verificó de forma manual.

1. **Exitosos (25):** `CP001–CP025`. 
   * `CP011` valida la técnica de filtrado (`TableRowSorter`) sobre una tabla en memoria, no el formulario `FrmDashboardAdmin`. 
   * `CP023`: la búsqueda en el código confirma que solo `FrmLogin` abre `FrmDashboardAdmin` (`case 1`) y que `FrmDashboardUsuario` y `FrmTecnicoTickets` no tienen rutas hacia administración; además se comprobó a mano con una cuenta de cada rol.
2. **Defectos (4, todos corregidos y re-ejecutados en verde):** 
   * `CP014`: `crearTicketConBalanceo` aceptaba título y descripción vacíos y consumía un código.
   * `CP021`: `cambiarEstadoTicket` permitía modificar un ticket `CERRADO`.
   * `CP025`: `MySQLConnection.desconectar()` no cerraba la conexión y esta era `static`, por lo que al crear unos 35 tickets seguidos MariaDB respondió *"Too many connections"*.
   * `RNF01` (prueba de seguridad adicional): las contraseñas se guardaban en texto plano y la comparación no distinguía mayúsculas; ahora se guardan con hash **PBKDF2 con sal**.
3. **Rendimiento (RNF02, meta menor a 3 s):** 
   * Login con p95 de **87 ms** (14 ms antes del hash) y creación completa de ticket con p95 de **72 ms**.
4. **Estrés de lectura (login + listado de tickets, 10 a 150 usuarios simultáneos):** 
   * Sin errores hasta 50 usuarios (p95 máximo **652 ms**).
   * Con 100 usuarios: 4 de 600 operaciones fallidas (0,7 %).
   * Con 150 usuarios: 190 de 900 (21 %) con error *"Communications link failure"*, cerca del límite de 151 conexiones de MariaDB (`max_connections`), aunque los tiempos siguieron bajo 1,5 s. 
   * *Nota:* Cada operación abre su propia conexión, sin pool. **Mejora propuesta:** implementar un pool de conexiones. No se ejecutó la variante con escritura (creación simultánea de tickets).