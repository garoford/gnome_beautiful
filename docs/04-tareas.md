# De grafo a lista de tareas

La IA no inventa la cola desde un vibe. La deriva del grafo:

1. Nodos `mapped` con todos los padres `polished` | `wont-do` → estado `ready`.
2. Sort topológico. Empate: menor capa, luego más `must_not_break` (primero lo que más cosas sostiene).
3. Una sola tarea `in_progress` a la vez por franja. Dos agentes en el mismo CSS es como dos personas en el mismo archivo SCSS.
4. Cada tarea apunta a **un nodo** y carga su ficha. No “mejorar el shell”.

## Plantilla de tarea

```markdown
# TASK-<nnn>: <id-nodo> — <frase de usuario>

- Nodo: `sh-osd`
- Capa: shell
- Padres: tok-elevation, tok-motion
- No romper: sh-quicksettings, volumen de apps
- Capa máxima permitida: theme / gnome-shell css
- DoD: checklist de la skill + ficha del nodo
- Evidencia: before/after OSD vol y brightness, light+dark
- Iteraciones máx: 5
```

El agente no sale de esa tarjeta. Si descubre que el padre está mal, **reabre el padre**, no “arregla de paso” tres nodos.

## Cola v0 — franja de prueba (Fase 2)

Hasta que existan fichas reales, esta es la cola hipotética. El orden sí es el del grafo.

| # | Tarea | Nodo | Por qué ahora |
| --- | --- | --- | --- |
| 001 | Cerrar ritmo de espacio | `tok-space` | Suelo de todo |
| 002 | Cerrar radios | `tok-radius` | Ventanas, QS, OSD |
| 003 | Cerrar sombra/blur/dim | `tok-elevation` | Overview y menús |
| 004 | Cerrar motion | `tok-motion` | Overview, OSD, ws |
| 005 | Iconos symbolic consistentes | `tok-icon` | Top bar + QS |
| 006 | Top bar: densidad y alineación | `sh-topbar` | Chrome #1 |
| 007 | Reloj | `sh-clock` | Hijo de top bar |
| 008 | Indicadores de estado | `sh-status` | Hijo de top bar |
| 009 | Activities / hot corner | `sh-activities` | Mismo chrome |
| 010 | Quick Settings | `sh-quicksettings` | Superficie más “a medias” |
| 011 | OSD | `sh-osd` | Feedback físico |
| 012 | Overview composición | `sh-overview` | Marco de search/dash/grid |
| 013 | Search | `sh-search` | Spotlight de GNOME |
| 014 | Dash | `sh-dash` | Lanzar / running |
| 015 | App grid + folders | `sh-appgrid`, `sh-appfolder` | Pueden ir juntas si el CSS es el mismo |

Después, y solo después: microfunciones `fx-osd-anchor`, `fx-qs-subpage`, `fx-tile-preview`.

## Qué escribe el agente al terminar una tarea

En la ficha del nodo:

- `status: polished` (o `needs-human` + por qué).
- Diff de archivos.
- Ruta de evidencias (`evidence/<id>/before.png`, `after.png`).
- Vecinos re-verificados.
- Iteraciones usadas.

En la cola: la tarea se tacha, los hijos que quedaron `ready` suben.

## Tareas que la IA no debe generar

- “Hacer GNOME como macOS”.
- “Rediseñar el overview”.
- Cualquier nodo `unmapped` (no hay contexto real).
- Un nodo cuyo padre sigue `in_progress`.
- Parche de Mutter como primera opción de una tarea de spacing.
