# Proyecto 8: Casos de prueba, Kolibri (EduAula Rural)

## 1. Resumen del proyecto

| Campo | Detalle |
|---|---|
| Producto probado | Kolibri 0.19.5 (plataforma de aprendizaje offline) |
| Escenario | EduAula Rural: escuela piloto con conectividad limitada |
| Entorno | Docker: instancia A (localhost:8080, contenedor p8-kolibri-a) e instancia B (127.0.0.1:8090, contenedor p8-kolibri-b) |
| Contenido de prueba | Khan Academy (Español), 5 recursos (7 MB) |
| Centro | EduAula Rural - Escuela Piloto (Formal, sin acceso anónimo, estudiantes sin contraseña) |
| Roles probados | Superadmin (admin_eduaula), Tutor (ana_docente), Estudiantes (luis_estudiante, maria_estudiante) |
| Grupo y lección | Matemáticas 3.º - Grupo A. Lección "Multiplicación - Práctica semanal" |
| Período de ejecución | 7 al 15 de diciembre de 2026 |
| Evidencias | Capturas P8-01 a P8-133 (el repositorio incluye una selección en `docs/evidence/`) |

## 2. Resumen de resultados

| Resultado | Casos |
|---|---|
| Pasa | 31 |
| Falla | 1 (TC-02, BUG-01) |
| Esperado (comportamiento propio de Kolibri) | 2 (TC-14, TC-15) |
| Por diseño | 1 (TC-34) |
| **Total ejecutados** | **35** |

Bugs abiertos: 1 (BUG-01, alto). Observaciones: 7 (OBS-01 a OBS-07).

## 3. Casos de prueba

### 3.1 Configuración inicial e importación

| ID | Módulo | Caso | Resultado esperado | Resultado | Evidencia |
|---|---|---|---|---|---|
| TC-01 | Configuración inicial | Asistente de configuración en A | El asistente crea el centro, el superadmin y deja Kolibri operativo | Pasa | P8-01 a P8-14 |
| TC-02 | Configuración inicial | Importar centro en B (1.er intento) | El asistente importa el centro desde A | **Falla** (BUG-01) | P8-24 a P8-30 |
| TC-03 | Configuración inicial | Importar centro en B (2.º intento) | El asistente importa el centro desde A | Pasa | P8-31 a P8-34 |
| TC-04 | Contenido | Importar canal desde Kolibri Studio en A (5 recursos, 7 MB) | El canal y los recursos quedan disponibles | Pasa | P8-40 a P8-45 |
| TC-05 | Contenido | Ver y abrir contenido en A | El recurso se abre y se reproduce | Pasa | P8-46, P8-47 |

### 3.2 Usuarios, grupos y lecciones

| ID | Módulo | Caso | Resultado esperado | Resultado | Evidencia |
|---|---|---|---|---|---|
| TC-06 | Usuarios | El formulario de usuario cambia según el rol | Los campos y opciones se adaptan al tipo de usuario | Pasa | P8-48, P8-49 |
| TC-07 | Usuarios y grupos | Crear 4 usuarios, crear grupo, asignar tutora e inscribir estudiantes | Usuarios y grupo creados con las relaciones correctas | Pasa | P8-50 a P8-58 |
| TC-08 | Roles | Ana (tutora) solo ve el panel Tutor | Ana accede únicamente a su ámbito | Pasa | P8-59 |
| TC-09 | Lecciones | Crear lección y agregar 2 recursos | La lección queda guardada con sus 2 recursos | Pasa | P8-60 a P8-67 |
| TC-10 | Lecciones | Lección oculta no visible al estudiante | El estudiante no ve la lección | Pasa | P8-72 |
| TC-11 | Lecciones | Publicar lección la hace visible al estudiante | El estudiante ve la lección | Pasa | P8-73 a P8-75 |

### 3.3 Ejercicios y registro de progreso

| ID | Módulo | Caso | Resultado esperado | Resultado | Evidencia |
|---|---|---|---|---|---|
| TC-12 | Ejercicios | Respuesta correcta sin pista | Se registra ✔ | Pasa | P8-77, P8-81 |
| TC-13 | Ejercicios | Salir del ejercicio sin usar pista | No se registra intento | Pasa | P8-82, P8-83 |
| TC-14 | Ejercicios | Salir del ejercicio después de usar una pista | Queda un punto (•) | Esperado (comportamiento de Kolibri desde v0.10) | P8-84, P8-85 |
| TC-15 | Ejercicios | Respuesta correcta usando pista | Mensaje "¡Genial!" y punto, sin ✔ | Esperado | P8-86 |

### 3.4 Sincronización y offline

| ID | Módulo | Caso | Resultado esperado | Resultado | Evidencia |
|---|---|---|---|---|---|
| TC-16 | Contenido | Importar canal en B desde A (red local) | B obtiene el canal sin internet | Pasa | P8-87 a P8-91 |
| TC-17 | Sincronización | Sincronizar A hacia B: usuarios pasan de 1 a 4 | B recibe los 4 usuarios | Pasa | P8-92 a P8-95 |
| TC-18 | Sincronización | Grupo y lección llegan a B | B muestra el grupo y la lección | Pasa | P8-96, P8-97, P8-99 |
| TC-19 | Sincronización | Progreso de Luis hecho en A es visible en B | El progreso aparece en B | Pasa | P8-98 |
| TC-20 | Offline | Con A apagado, B funciona y registra una respuesta | B opera de forma independiente | Pasa | P8-100, P8-101 |
| TC-21 | Sincronización | Sincronizar B hacia A: el ✔ llega a A | A recibe la respuesta registrada en B | Pasa | P8-102, P8-103 |

### 3.5 Permisos por rol

| ID | ID original | Caso | Resultado esperado | Resultado | Evidencia |
|---|---|---|---|---|---|
| TC-22 | PERM-01 | Estudiante (Luis): menú solo con Aprender | Solo ve Aprender | Pasa | P8-105 (extra P8-115, María) |
| TC-23 | PERM-02 | Luis abre /coach/ | Acceso bloqueado | Pasa | P8-106 |
| TC-24 | PERM-03 | Luis abre /facility/#/users | Acceso bloqueado | Pasa | P8-107 |
| TC-25 | PERM-04 | Luis abre /device/#/content | Acceso bloqueado | Pasa | P8-108 |
| TC-26 | PERM-05 | Ana: menú con Aprender y Tutor, sin Centro educativo ni Dispositivo | Solo ve esas dos secciones | Pasa | P8-109 |
| TC-27 | PERM-06 | Ana abre /device/ | Acceso bloqueado | Pasa | P8-110 |
| TC-28 | PERM-07 | Ana abre /facility/#/users | Acceso bloqueado | Pasa | P8-111 |
| TC-29 | PERM-08 | Admin: menú con las 4 secciones y permisos del dispositivo | Ve Aprender, Tutor, Centro educativo y Dispositivo | Pasa | P8-112, P8-114 |
| TC-30 | PERM-09 | En B, Luis abre /coach/ | Bloqueado igual que en A | Pasa | P8-113 |

### 3.6 Configuración del dispositivo y validación

| ID | ID original | Caso | Resultado esperado | Resultado | Evidencia |
|---|---|---|---|---|---|
| TC-31 | CFG-01 | Desmarcar "Permitir a los estudiantes descargar recursos" | Luis pierde "Mis descargas" | Pasa | P8-116 a P8-119 |
| TC-32 | CFG-02 | Desmarcar la página "Tutorizar" | Ana pierde "Tutor" | Pasa | P8-120, P8-121 |
| TC-33 | CFG-03 | Activar "Permitir explorar recursos sin iniciar sesión" | La Biblioteca es visible sin sesión (probado en Chrome) | Pasa | P8-122 a P8-124 |
| TC-34 | CFG-04 | Comparar configuración de A y B | Descargas de estudiantes marcada en A y desmarcada en B | Por diseño (la configuración es por dispositivo y no se sincroniza) | P8-116, P8-117, P8-126 |
| TC-35 | VAL-01 | Verificar tablas logger_* en la base SQLite de A | Existen las tablas de registro de progreso | Pasa | P8-127 |

Nota: la configuración de A se restauró al estado original después de las pruebas CFG (modo "Los estudiantes deben iniciar sesión para explorar recursos", descargas y Tutorizar marcadas). Evidencia: P8-133.

## 4. Validación cruzada interfaz vs base de datos

Se consultó la base SQLite de la instancia A para comparar lo registrado con lo mostrado en pantalla.

| Verificación | Resultado | Evidencia |
|---|---|---|
| logger_attemptlog: 7 intentos (4 de Luis, 3 de María). Correcta sin pista guarda correct=1 y hinted=0. Con pista guarda correct=0 y hinted=1. Ningún intento con correct=0 y hinted=0 (confirma TC-13) | Coincide con la interfaz | P8-128, P8-129 |
| logger_masterylog: 1 registro por usuario (admin, Luis, María), todos con complete=0 | Coincide con el estado "Ha iniciado" del panel Tutor | P8-130, P8-132 |
| logger_usersessionlog: sesiones de cada usuario con horarios consistentes con los intentos | Coincide | P8-131 |
| Panel Tutor: 2 de 2 han iniciado, ninguno completado (requisito: 5 correctas de las últimas 7) | Coincide con la base de datos | P8-132 |

Observación de la validación: el masterylog de admin_eduaula (9-dic, 18:00 hora Cancún) no tiene intentos asociados. Se interpreta como apertura del ejercicio sin responder durante la preparación de la lección. Pendiente de confirmar, sin impacto en los resultados.

## 5. Reporte de bugs

### BUG-01: El asistente de importación del centro queda bloqueado tras un error de red transitorio

| Campo | Detalle |
|---|---|
| Severidad | Alta |
| Frecuencia | Intermitente (1 de 2 intentos) |
| Entorno | Kolibri 0.19.5, instancia B (Docker), importación de centro desde A |
| Evidencia | P8-24 a P8-31 |

**Pasos para reproducir**
1. Iniciar el asistente de configuración en B y elegir importar un centro existente desde A.
2. Ocurre un error de red transitorio (`No socket available`) durante la importación.
3. Observar el comportamiento del asistente.

**Resultado actual**
- El error de red no se maneja.
- El asistente salta el paso "Crear super administrador" y envía un superusuario vacío (la API `tasks/` responde 400).
- Se muestra un mensaje de error genérico.
- El botón "Reintentar" no hace nada y la pantalla queda atrapada.

**Resultado esperado**
- El asistente informa del error de red con un mensaje claro.
- No avanza ni envía datos vacíos.
- "Reintentar" repite la operación o permite volver al paso anterior.

**Solución temporal**
- Repetir el proceso. En el segundo intento la importación se completó (TC-03).

## 6. Observaciones

| ID | Severidad | Descripción | Estado | Evidencia |
|---|---|---|---|---|
| OBS-01 | Informativa | "Mis descargas" aparece en A y no en B por la opción "Permitir a los estudiantes descargar recursos" (marcada en A, desmarcada en B). La configuración es por dispositivo | Cerrada (por diseño) | P8-116, P8-117, P8-126 |
| OBS-02 | Baja | Al importar desde A, "Seleccionar todo" muestra estado intermedio (−) y el texto "Ningún recurso seleccionado". En A la lista salía vacía | Abierta | P8-42, P8-89 |
| OBS-03 | Baja | La importación desde un par muestra el canal completo (23,995 recursos, 39 GB) aunque A solo tiene 5 recursos | Abierta | P8-89 |
| OBS-04 | Baja (UX) | No se explica al estudiante por qué una respuesta correcta con pista no cuenta como ✔ | Abierta | P8-86 |
| OBS-05 | Baja (seguridad/UX) | En páginas bloqueadas (coach y facility) se muestran las pestañas de navegación de esa sección a usuarios sin permiso. No se expone ningún dato | Abierta | P8-106, P8-107, P8-111 |
| OBS-06 | Baja (texto de interfaz) | El diálogo "Reinicio del servidor" al guardar la configuración habla de desmarcar páginas aunque el cambio sea otro, y no explica claramente el reinicio | Abierta | P8-125 |
| OBS-07 | Baja (localización) | En el informe del Tutor, el campo "Tiempo sugerido" muestra "Not available" en inglés dentro de una interfaz en español (es-419) | Abierta | P8-132 |

## 7. Conclusiones

- De 35 casos ejecutados, 31 pasan, 2 son comportamiento esperado de Kolibri, 1 es por diseño y 1 falla (BUG-01).
- El flujo principal de aprendizaje offline funciona: contenido, lecciones, ejercicios, sincronización entre dispositivos y operación con una instancia apagada.
- El control de permisos por rol funciona en las 9 pruebas de acceso, en A y en B.
- El registro de progreso fue verificado contra la base de datos y coincide con lo que muestra la interfaz.
- El hallazgo principal es BUG-01: el asistente de importación no maneja errores de red y puede dejar al usuario atrapado en un entorno con conectividad inestable, que es justo el escenario objetivo de EduAula Rural.
