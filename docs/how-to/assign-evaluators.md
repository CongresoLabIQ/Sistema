# Cómo asignar evaluadores manualmente

> **Problema:** Necesitas decidir qué profesores reciben trabajos como evaluadores
> **Solución:** Control de elegibilidad y asignación manual desde el panel de administración

---

## Controlar quién recibe asignaciones automáticas

1. Inicia sesión como **administrador**
2. Abre la pestaña **Evaluadores** en la barra inferior (también puedes usar
   **"Gestionar evaluadores"** desde el Dashboard)
3. La tabla única muestra nombre, actividad, grupo, trabajos de Fase 1 y Fase 2
4. Usa el interruptor **"Recibe asignaciones"** para activar o desactivar a alguien

Los evaluadores desactivados no se usan en las asignaciones automáticas, pero el
administrador todavía puede asignarles un trabajo manualmente.

---

## Completar trabajos que no tienen 3 evaluadores

Usa **"Completar Fase 1"** o **"Completar Fase 2"** en la sección **Reparto de trabajos**
de la pestaña **Evaluadores**. El sistema
solo agrega evaluadores a los trabajos que tienen menos de 3 y respeta conflictos de
grupo y asesoría. Es la forma recomendada cuando un profesor se registró después de
la asignación inicial.

---

## Redistribuir asignaciones pendientes

Si varios profesores quedaron sin trabajo, usa **"Redistribuir Fase 1"** o
**"Redistribuir Fase 2"**. El sistema:

- Quita **solo** las asignaciones pendientes
- Conserva intactas las evaluaciones ya completadas
- Reparte de nuevo la carga entre los evaluadores activos

---

## Asignación manual de un trabajo

1. En la tabla de trabajos, haz clic en **"Ver evaluadores"**
2. Revisa quiénes están asignados y su estado
3. En **"Asignar evaluador manualmente"**, elige un profesor y pulsa **"Asignar"**
4. Para retirar a alguien pendiente, usa **"Quitar"** junto a su nombre

El trabajo cambia automáticamente a estado `under_review`.

---

## Verificación de conflictos

El sistema valida automáticamente que el evaluador:

- ❌ **No pertenezca al mismo grupo** que los estudiantes del trabajo
- ❌ **No sea el profesor a cargo** del trabajo (autoevaluación)
- ✅ Si hay conflicto, verás un mensaje de error y deberás elegir otro evaluador

---

## Notas importantes

- Cada trabajo necesita **3 evaluadores** como mínimo
- Los evaluadores solo ven trabajos que les fueron asignados
- No se puede quitar una asignación que ya fue evaluada (completada)
