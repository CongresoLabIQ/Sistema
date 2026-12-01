# Flujo de evaluación

> **Audiencia:** Administradores y desarrolladores que desean entender el pipeline completo de evaluación

---

## Las dos fases

El congreso utiliza un sistema de **evaluación en dos fases**:

```
Fase 1 (Documental)              Fase 2 (Presentación)
─────────────────────            ─────────────────────
Evaluación de trabajos           Evaluación de presentaciones
escritos mediante rúbrica        orales/cartel en vivo
   ↓                                     ↓
3 evaluadores por trabajo         Jurados asignados por sala
Rúbrica de 23 rubros (100 pts)   6 criterios temáticos
```

---

## Fase 1: Evaluación documental

### 1. Asignación

Cada trabajo recibe **3 evaluadores**, seleccionados con estas reglas:

1. **Filtro de conflicto:** Se excluyen evaluadores que:
   - Imparten clases al mismo grupo del trabajo (`tieneConflictoDeGrupo`). La comparación usa solo los últimos tres caracteres del grupo, porque el primer dígito cambia según el semestre (p. ej. `3851` y `4851` son el mismo grupo).
   - Son el profesor a cargo o uno de los asesores del trabajo (`esAutoEval`)
2. **Balance de carga:** Los evaluadores con menos asignaciones actuales tienen prioridad
3. **Distribución:** Se asignan hasta 3 evaluadores por trabajo

### 2. Rúbrica

La rúbrica se califica **rubro por rubro**; el sistema suma los subtotales de cada categoría.

| Categoría | Rubros | Puntos |
|---|---|---:|
| Título del proyecto | Breve y claro · Refleja el contenido central | 2 |
| Semestre que cursa | Indica el número de semestre | 1 |
| Autores | Formato solicitado · Profesor(a) a cargo primero | 2 |
| Resumen | Breve y conciso · Contribución · Límite de 250 palabras | 10 |
| Palabras clave | Cinco palabras · Identifican el tema central | 2 |
| Objetivo general | Explícito · Congruente con el título · Verbo en infinitivo | 10 |
| Introducción | General a particular · Justificación · Citas con corchetes numerados | 10 |
| Metodología | Permite replicar y validar los resultados | 20 |
| Resultados | Hallazgos claros y lógicos · Refleja la metodología | 25 |
| Conclusiones | Aportaciones o hallazgos · Relevancia | 15 |
| Referencia | Formato solicitado · Citadas en la introducción | 3 |

**Total: 100 puntos**

> El límite de 250 palabras forma parte del rubro **Resumen** (2 pts). Ya no existe un rechazo automático por extensión ni criterios de pertinencia.

---

## Dictaminación masiva (`batchFinalize`)

### Algoritmo

```
Entrada: works + evaluations
Salida: Cada work con status actualizado

Para cada work con >= 2 evaluaciones:
  avgScore = promedio(total_score)

  // Clasificación intra-semestre
  Si avgScore < 60:
    status = rejected
    continue

  Si rank == 0:  // Mejor puntuado del semestre
    status = accepted_oral
    sala = UMIEZ
  Si rank == 1:  // Segundo mejor
    status = accepted_oral
    sala = Auditorio Principal
  Si rank >= 2:
    status = accepted_poster
```

### Generación de horarios

Para presentaciones orales:

1. Se agrupan por sala (UMIEZ, Auditorio Principal)
2. Dentro de cada sala, se intercalan ciclos: Básico → Intermedio → Terminal
3. El orden dentro de cada ciclo es aleatorio (shuffle)
4. Cada presentación recibe **20 minutos**
5. Inicio: **10:00 AM**

### Notificaciones

Se envía correo a cada estudiante con:
- Resultado (aceptado/rechazado)
- Lugar y hora (si aplica)
- Retroalimentación textual de todos los evaluadores

---

## Fase 2: Evaluación en vivo

### Asignación de jurados

Los evaluadores se dividen en dos grupos:
- **Grupo A** (primera mitad): Evalúa en UMIEZ
- **Grupo B** (segunda mitad): Evalúa en Auditorio Principal

Ambos grupos evalúan pósters.

### Rúbrica de presentación

| Criterio | Descripción |
|---|---|
| S1 — Material didáctico | Calidad de diapositivas/apoyos visuales |
| S2 — Dominio del tema | Conocimiento y profundidad |
| S3 — Claridad | Exposición clara y estructurada |
| S4 — Estructura | Organización de la presentación |
| S5 — Tono de voz | Volumen, ritmo y entusiasmo |
| S6 — Tiempo | Ajuste al tiempo asignado |

### Cálculo de ganadores

```
live_score = promedio(total_score de todos los jurados)
```

Los ganadores se determinan por ciclo académico:

| Ciclo | Semestres | Premios |
|---|---|---|
| **Básico** | 1ro - 3ro | Top 2 oral + Top 2 cartel |
| **Intermedio** | 4to - 6to | Top 2 oral + Top 2 cartel |
| **Terminal** | 7mo - 9no | Top 2 oral + Top 2 cartel |

**Total: 12 ganadores** (6 oral + 6 cartel)

---

## Diagrama de estados del trabajo

```
                ┌──────────┐
                │ Pending  │
                └────┬─────┘
                     │ Asignación de evaluadores
                     ▼
             ┌──────────────┐
             │ Under Review │
             └──────┬───────┘
                    │ Dictaminación
                    ▼
         ┌──────────┼──────────┐
         ▼                     ▼
   ┌────────────┐        ┌──────────┐
   │ Aceptado   │        │ Rejected │
   │ (oral o    │        └──────────┘
   │  póster)   │
   └──────┬─────┘
          │ Evaluación en vivo
          ▼
   ┌──────────────┐
   │ Live Score   │ → Ganadores
   └──────────────┘
```

---

## Reglas de negocio clave

1. **Mínimo 2 evaluaciones** por trabajo para dictaminar
2. **Score total < 60** → rechazo
3. **Top 2 por semestre** → oral (el resto aceptado va a póster)
4. **20 minutos** por presentación oral
5. **12 certificados** de ganadores (2 por categoría × 3 ciclos × 2 modalidades)
