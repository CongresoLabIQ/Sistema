# Changelog

## [1.9.2] — 2026-12-02

### Changed
- **Nueva pestaña "Evaluadores":** todo lo relacionado con jueces sale del Dashboard y se concentra en una sección propia accesible desde la barra inferior. Incluye un resumen de registrados, activos, ausentes y sin carga.
- **Tabla única de evaluadores:** nombre, actividad, grupo, trabajos de Fase 1, trabajos de Fase 2, interruptor de asignaciones automáticas y acciones para marcar ausente, reactivar o sustituir. Sustituye las tres tablas separadas (asignación, actividad y evaluadores en vivo).
- **Reparto de trabajos:** los botones Completar/Redistribuir de Fase 1 y Fase 2, las notificaciones a jueces, el juez de emergencia y el envío de agendas viven ahora en la pestaña de Evaluadores.
- El Dashboard conserva el botón **Gestionar evaluadores**, que abre la nueva pestaña, y un indicador de solicitudes de ayuda pendientes en la navegación inferior.
- Caché PWA renovada a `labiq-v17`.

## [1.9.1] — 2026-12-02

### Fixed
- **Evaluación móvil — sliders menos sensibles:** un toque accidental sobre la pista de la barra de puntuación ya no modifica la calificación. El valor solo cambia al arrastrar el pulgar o al usar los nuevos botones **− / +**, que tienen área táctil amplia.
- **Retroalimentación que “atrapaba” el cursor:** al tocar la rúbrica o cualquier otra parte del modal se cierra el teclado del campo de comentarios. Se añadió el botón **“↑ Volver a la rúbrica”**, que cierra el teclado y regresa al último rubro modificado.
- **Controles de Fase 2:** las barras de la evaluación presencial reciben el mismo tratamiento táctil y los botones de paso.
- Caché PWA renovada a `labiq-v16`.

## [1.9.0] — 2026-12-02

### Added
- **Control de evaluadores desde el admin:** nueva tarjeta “Asignación de evaluadores” con la carga de cada profesor en Fase 1 y Fase 2 y un interruptor para decidir quién recibe asignaciones automáticas (`setEvaluatorEligibility`, configuración `assignment_excluded_evaluators`).
- **Completar asignaciones faltantes:** `assignAllPending` y `assignLiveWorks` ahora rellenan hasta 3 evaluadores los trabajos `pending`, `under_review` y aceptados que tengan menos, en lugar de ignorar los que ya estaban en revisión. Así los profesores que se registran tarde también reciben trabajos.
- **Redistribuir pendientes:** acciones `redistributeAssignments` y `redistributeLiveAssignments` que quitan solo asignaciones no completadas y reparten la carga entre los evaluadores activos, conservando las evaluaciones ya realizadas.
- **Asignación manual por trabajo:** el modal “Ver evaluadores” permite agregar a un profesor concreto (con validación de conflictos de grupo/asesoría) y quitar asignaciones pendientes (`unassignWork`).

### Changed
- La asignación automática solo considera evaluadores activos para asignación y conserva la separación por sede de Fase 2 (UMIEZ vs. resto de auditorios).
- Caché PWA renovada a `labiq-v15`.
## [1.8.0] — 2026-12-01

### Added
- **Nueva rúbrica de Fase 1 (32° Congreso Estudiantil de Ingeniería Química):** 11 categorías y 23 rubros que suman 100 puntos, con subtotales automáticos por categoría. Se añaden Título (2), Semestre (1) y Autores (2); Metodología sube a 20 y Resultados a 25.
- **Versión visible del backend:** el Dashboard del admin muestra un badge (`Backend v1.8.0`) alimentado por `BACKEND_VERSION` en `getConfig`. Si el backend no reporta versión, el badge avisa que hay que redesplegar `Code.gs`.
- **Aviso de retroalimentación incompleta:** si al enviar una evaluación de Fase 1 el comentario tiene menos de 50 caracteres, el campo parpadea en rojo y aparece un panel indicando cuántos caracteres faltan. Los rubros pueden quedar en 0 sin penalización.

### Changed
- Se eliminan el bloque de **"¿Cumple con la extensión?"** (rechazo automático) y los criterios de **Pertinencia**. El límite de 250 palabras queda como rubro de 2 pts dentro de Resumen.
- `submitEvaluation` ya no envía `score_pertinencia` ni `cumple_extension`; el backend los ignora si no llegan.
- La dictaminación masiva clasifica únicamente por `total_score` (< 60 pts → rechazo).
- Tutorial del evaluador, documentación y README actualizados a la nueva rúbrica. Caché PWA renovada a `labiq-v14`.

## [1.7.0] — 2026-11-23

### Added
- **Operación en vivo (portado de EncuentroIQ):** panel admin con estado de evaluadores, solicitudes de ayuda y asignaciones en vivo (`getLiveAdminDashboard`, `getPendingHelpSummary`), acciones `setEvaluatorStatus`, `markEvaluatorAbsent`, `reactivateEvaluator`, `resolveHelpRequest` y `reassignLiveEvaluator` con auditoría en `reassign_log`. La actividad automática ya no sobrescribe los estados manuales `absent`/`finished`.
- **Mesa de ayuda sin Web Push:** `requestHelp` registra solicitudes en `help_requests` y, si se configura `help_email`, envía un correo de aviso. Se excluyó deliberadamente el paquete de notificaciones push/VAPID.
- **Correos y horarios:** `notifyFinalResults`, `notifyEventReminder`, `notifyAgendaCorrection` (con filtro opcional por facultad), `assignSchedules` (modo Congreso y modo Encuentro) e `importFesZaragoza` (CSV/URL de hoja, con creación de alumnos).
- **Fase 2 y premiación:** `submitPresentation` guarda PDF/PPTX en `oral_presentations` y expone `presentation_url` en `getStudentWorks`; `generatePremiacionMasiva` unifica la generación de reconocimientos con PDF individuales y PDF global opcional, y `generateCertificates` ahora usa el lugar calculado.

### Changed
- `getConfig` incluye `presentation_deadline`; `notifyFinalResults` valida rol de administrador.
- Documentación actualizada (`api.md`, `configuration.md`, `data-model.md`) y caché PWA renovada a `labiq-v9`.

## [1.6.0] — 2026-11-17

### Added
- **Correo del profesor:** el formulario de envío de trabajos solicita el correo del profesor/asesor y, al registrar el trabajo, se le envía una notificación con todos los datos capturados y un enlace al PDF. Requiere la columna `profesor_email` en la hoja `works` (ver `docs/reference/data-model.md`).
- **Tutorial del estudiante:** el simulador incluye el nuevo campo de correo del profesor.

### Changed
- Caché PWA renovada a `labiq-v8`.

## [1.5.9] — 2026-11-17

### Added
- **Convocatoria:** nuevo botón en "Recursos y Plantillas Oficiales" que abre la convocatoria en PDF desde Google Drive. La fila pasa a 4 columnas y la caché PWA se renueva a `labiq-v7`.

## [1.5.8] — 2026-11-17

### Changed
- **Formato de Resumen:** el botón abre directamente el PDF en Google Drive y su etiqueta ahora indica `(PDF)`. La caché PWA se renueva a `labiq-v6`.

## [1.5.7] — 2026-11-17

### Changed
- **Recursos en espera:** los tres botones de "Recursos y Plantillas Oficiales" (resumen, cintillo y presentación) ahora llevan a `download.html`, que muestra "No está lista para su descarga. Vuelve pronto." Se renueva la caché PWA a `labiq-v5`.

## [1.5.6] — 2026-11-17

### Changed
- **Identidad restaurada a Congreso LABIQ:** títulos, meta descripciones, encabezados, hero de inicio (32° Edición), tutorials, PWA (`manifest.json`) y documentación vuelven a usar "Congreso Estudiantil de Laboratorios de Ingeniería Química" / "Congreso LABIQ". La caché del service worker se renueva a `labiq-v4` para propagar el cambio. No se modificó la lógica de los modos FESZ/EncuentroIQ ni las evaluaciones.

## [1.5.5] — 2026-10-11

### Added
- **Avance de evaluadores (realizadas / asignadas):** La sección "Actividad de Evaluadores" del panel admin ahora muestra las evaluaciones hechas sobre las asignadas (p. ej. `2 / 5`) con una barra de progreso. Se calcula como asignaciones completadas sobre el total asignado, sumando Fase 1 + Fase 2, por lo que nunca supera el 100% (`admin-dashboard.html`, `Code.gs`).

## [1.5.4] — 2026-10-11

### Fixed
- **Envío de evaluaciones (Fase 1):** El panel del evaluador no cargaba `js/app.js`, por lo que `showToast()` no existía y cualquier error/aviso lanzaba un `ReferenceError`. Esto impedía avisar cuando la retroalimentación tenía menos de 50 caracteres (la evaluación no se enviaba y el botón parecía no responder) y evitaba refrescar la lista tras un envío exitoso. Se incluye `js/app.js` en `evaluator-dashboard.html`.
- **Acceso de evaluadores:** El inicio de sesión comparaba el correo de forma estricta (sensible a mayúsculas y espacios), por lo que variaciones como `Juan@UNAM.mx` o espacios finales devolvían "Credenciales inválidas". Ahora el correo se normaliza (recorta espacios y compara en minúsculas) en `login` y `register` (`Code.gs`).
- **Login robusto en el navegador:** `handleLogin()` ya no depende de `e.submitter` (que puede ser `null` en algunos navegadores) y recorta el correo antes de enviarlo (`js/app.js`).

### Changed
- **Contador de retroalimentación:** El modal de Fase 1 muestra un contador de caracteres y el mínimo requerido (50) para evitar envíos rechazados por retroalimentación corta (`evaluator-dashboard.html`).
- **Caché PWA:** Se actualiza la versión del service worker a `fesz-9no-v3` para propagar los cambios (`service-worker.js`).

## [1.5.3] — 2026-09-01

### Changed
- **Corrección de ordinales:** "9no Encuentro" → "9° Encuentro" en títulos de página, meta tags y hero banner (`index.html`).
- **Títulos uniformizados:** Se eliminan referencias residuales a "Congreso LABIQ" en los títulos de tutoriales y se unifica el formato "Encuentro FESZ" (`register.html`, `submit-work.html`, `tutorial-estudiante.html`, `tutorial-evaluador.html`).
- **Formato CSS legible:** Reglas CSS del tutorial del evaluador expandidas de una-línea-a-propiedad para mejor mantenibilidad (`tutorial-evaluador.html`).
- **Indentación consistente:** Se estandariza la indentación a 4 espacios en los tutoriales (`tutorial-estudiante.html`, `tutorial-evaluador.html`).

## [1.5.2] — 2026-08-14

### Changed
- **Nombre oficial del evento:** Todas las páginas renombran el evento a "Encuentro Estudiantil de Ingeniería Química - FESZ" (`index.html`, `login.html`, `register.html`, `admin-dashboard.html`, `evaluator-dashboard.html`, `student-dashboard.html`, `submit-work.html`, `download.html`, `encuesta-satisfaccion.html`, `reset-password.html`, `set-new-password.html`, tutoriales, `404.html`, `README.md`, `docs/index.md`, `manifest.json`).

### Removed
- **Propuestas de rediseño eliminadas:** Se elimina el directorio `propuesta-rediseno/` completo (banner, CSS, HTML y documentos de implementación de las 4 variantes y el tema UNAM).

## [1.5.1] — 2026-08-13

### Changed
- **Botón de modo oscuro siempre abajo:** El toggle de tema ahora queda fijo en la esquina inferior derecha en todas las páginas (antes estaba arriba fuera de los dashboards). Cuando hay botón flotante de cerrar sesión, se alinea a su lado; en el panel admin sube junto a la barra inferior de navegación (`css/style.css`).

## [1.5.0] — 2026-08-11

### Changed
- **Evento acotado a FES Zaragoza:** Se eliminan las entidades Facultad de Química y FES Cuautitlán del footer (`download.html`, `encuesta-satisfaccion.html`), del selector de facultad en los tutoriales (`tutorial-estudiante.html`, `tutorial-evaluador.html`) y de las propuestas de rediseño (`propuesta-rediseno/`).
- **Botones en modo oscuro:** `.btn-gold` ahora usa texto azul marino (`#001530`) legible sobre fondo dorado (antes usaba `--primary-dark`, que en modo oscuro resultaba ilegible). Se agregan variantes oscuras para `.btn-primary`, `.btn-dark`, `.btn-secondary`, `.btn-outline-danger` y `.btn-outline-accent`.

### Fixed
- **Horario con apóstrofe literal:** `batchFinalize` escribía `'10:00` (el apóstrofe quedaba como parte del valor). Ahora se fuerza formato de texto con `setNumberFormat('@')` antes de `setValue()`, evitando horarios mal mostrados/agrupados en el admin.
- **IDs duplicados en envíos simultáneos:** `submitWork` serializa `generarShortId` + `appendRow` con `LockService.getScriptLock()`, evitando `short_id` repetidos por concurrencia.
- **Sesión con localStorage corrupto:** `getSession()` envuelve `JSON.parse` en `try/catch` y devuelve `null` en lugar de romper la app.
- **Código muerto eliminado:** `updateWorkStatus` y `finalizeAndNotify` en `api-client.js` (apuntaban a acciones inexistentes en el backend) y `handleRegister` en `js/app.js` (duplicaba el registro sin enviar grupos/código de evaluador).

## [1.4.0] — 2026-08-10

### Added
- **Página 404 personalizada:** `404.html` con icono SVG, título, descripción y botón "Volver al Inicio".
- **Tutoriales interactivos:** `tutorial-estudiante.html` y `tutorial-evaluador.html` con overlay guiado, simuladores de registro/envío, práctica de rúbricas con sliders y mini-quiz final.
- **Modo oscuro completo:** Toggle fijo (sol/luna) en todas las páginas. Persiste en localStorage (`congresoLabIQ_theme`). Sobreescribe variables CSS `--primary` a `#4d9de0` y `--accent` a `#f0b830` en fondo oscuro. Overrides para Bootstrap y estados vacíos.
- **Skip link (accesibilidad):** Enlace "Saltar al contenido principal" en todas las páginas. Visible al hacer Tab. Apunta a `<main id="mainContent">`.
- **Toast accesible:** Contenedor `#toastContainer` con `role="status"` + `aria-live="polite"`; los toasts son anunciados por lectores de pantalla.
- **Meta descriptions SEO:** `<meta name="description">` en todas las páginas HTML del proyecto.
- **Empty state mejorado (student-dashboard):** Icono SVG en círculo, título descriptivo, texto explicativo y botón CTA "Enviar mi primer trabajo" (solo si las subidas están activas).
- **Split-view del evaluador:** Panel dividido PDF (50%) + rúbrica (50%) en desktop; modal en móvil. `getEmbeddablePdfUrl()` convierte URLs de Drive al formato `/preview`.
- **Bottom nav del administrador:** Navegación inferior fija con iconos SVG (Dashboard, Horarios, Fase 2). Reemplaza el sidebar.
- **Dashboard unificado (admin):** Pendientes, Dictaminar y Asignaciones fusionados en una sola vista con tabla de seguimiento filtrable.
- **Reconocimientos (Fase 2):** Pestaña dedicada para ganadores con medallas SVG y generación de constancias.
- **Backend `assignManualLive`:** Endpoint de asignación manual de emergencia Fase 2 con validación de duplicados y conflictos (bloquea evaluadores de la misma facultad).
- **Persistencia completa en Fase 2:** `submitLiveEvaluation` guarda los 8 sliders, los 10 checklist y el comentario en `live_evaluations`.
- **Botón flotante de cierre de sesión:** En student, evaluator y admin, con confirmación antes de salir.
- **Skeleton loading:** En los 3 dashboards (student, evaluator, admin).
- **Archivos del repositorio:** `LICENSE`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `.gitignore`, `.editorconfig`, `CHANGELOG.md` y GitHub Actions CI con plantillas de issues.

### Changed
- **Dark mode del evaluador:** `evaluator-dashboard.html` no carga `js/app.js`, por lo que inicializa el tema con script inline usando la misma clave `congresoLabIQ_theme`.
- **Refactor TECH-001/003/004:** Helper `esAutoEvaluacion(work, evaluator)` (compara contra cada asesor) usado en `assignWork`, `assignAllPending` y `assignLiveWorks`; `submitLiveEvaluation` reescrito con escritura por headers dinámicos.
- **Tema del Congreso en dashboards:** Clases `bg-unam`, `text-primary-theme`, `btn-unam`, `badge-oral`, `btn-outline-accent` y `eval-pdf-panel` en Fase 2 del evaluador y paneles.
- **Footer institucional:** Entidad participante (FES Zaragoza) y contacto `sistema.congresolabiq@gmail.com`.
- **Tipografía y color institucional:** Preload de Playfair Display + Inter; `theme-color` `#002147`.

### Fixed
- **BUG-001:** Badge de estatus con colores semánticos en dark mode.
- **Auto-evaluación con lista de asesores:** El chequeo "mismo profesor" ahora compara contra cada asesor separado por coma en asignaciones Fase 1 y Fase 2.
- **Body del admin sin `has-bottom-nav`:** Se agregó la clase faltante, corrigiendo el padding inferior y la posición del botón flotante sobre el bottom nav.

## [1.3.0] — 2026-07-13

### Added
- **Recuperación de contraseña autogestionada:** `reset-password.html` solicita un enlace por correo y `set-new-password.html` permite definir una nueva contraseña. Backend con acciones `forgotPassword` y `resetPassword`; tokens con expiración de 1 hora en la hoja `reset_tokens` (se crea automáticamente); `login.html` enlaza a `reset-password.html`.
- **Ver calificaciones:** Las evaluaciones completadas (Fase 1 y Fase 2) se muestran en modo solo lectura para el evaluador (banner "Evaluación enviada — solo vista previa", sliders/checklist deshabilitados).

### Note
Historial previo del proyecto Congreso LABIQ (registro, envío de resúmenes, evaluación por rúbrica, dictaminación, horarios y certificados).
