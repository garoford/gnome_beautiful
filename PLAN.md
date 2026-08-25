# Plan: pulir GNOME como sistema, no como parches sueltos

## Respuesta corta

**Sí es posible.** No como “la IA reescribe GNOME sola y queda como macOS”, sino como un sistema de tres piezas que sí encajan en Cursor:

1. **Skill de OS UI/UX** — criterio de pulido (GNOME HIG + barra de calidad tipo Apple, sin copiar chrome de macOS).
2. **Grafo del escritorio** — cada superficie y microfunción es un nodo; las aristas dicen qué depende de qué.
3. **Loop por tarea** — un agente toma un nodo *ready*, lo implementa, lo verifica contra la skill y el contexto del nodo, y no pasa al siguiente hasta `done` o hasta un tope de iteraciones.

Eso es exactamente el flujo que pediste:

> listar funciones → conectarlas como grafos → la IA arma la cola → cada tarea se pule al máximo con el contexto real de esa función.

## Qué ya existe y qué hay que crear

| Pieza | Estado |
| --- | --- |
| Skill pública “UI/UX para un sistema operativo / GNOME” | No existe algo usable. `apple-ui-designer` es iOS/app, no desktop Linux. `ui-ux-pro-max` es genérica y débil. |
| Skill de loop de Cursor | Existe. Despierta al agente cada N tiempo o cuando un archivo cambia. Sirve como reloj, no como diseñador. |
| Skill de OS UI/UX para este repo | Creada: `.cursor/skills/gnome-os-uiux/`. Spec en [docs/01-skill-os-uiux.md](docs/01-skill-os-uiux.md). |
| Mapa + grafo + cola | Se planifican aquí y se van llenando. No se inventan 400 nodos el día 1. |

La skill de Apple **no se usa como plantilla visual**. Es la barra de *cierre* (estética + microfunción). GNOME sigue hablando Adwaita. Semáforos, dock magnificado o menú global siguen fuera; las microfunciones al estilo Apple (el momento, no el widget) están dentro.

## Objetivo final

**Todos los detalles al nivel de cierre de Apple: estética y microfunciones.** No un GNOME “inspirado”. Un escritorio donde los huecos chicos (preview, undo, OSD, cursor, drag, vacíos, motion) están terminados.

- Se traduce el *trabajo* (qué siente el usuario), no el chrome de macOS.
- Se puede **inventar**, escribir **extensión/programa nuestro**, o **pinnear uno ajeno**.
- Default: **construir nosotros** cuando haya que interconectar nodos o no querer islas de settings. Reusar solo si es un bloque aislado, mantenido en GNOME 50, y no pelea con el overlay.
- Criterio completo: [docs/08-objetivo-apple-y-criterio-build.md](docs/08-objetivo-apple-y-criterio-build.md).

## Qué significa “pulir” aquí

GNOME ya es bonito e intuitivo. El estrés viene de **detalles incompletos**:

- Espaciado / radio / sombra / blur que no cierran entre shell y apps.
- Microinteracciones que existen a medias (OSD, toasts, overview, quick settings).
- Huecos de funcionalidad pequeña que macOS sí cerró (preview al tilear, undo claro, estados vacíos, feedback al arrastrar, etc.).

Caminos de implementación, de más integrado a más suelto:

```
theme / dconf  →  código nuestro (ext / bin / app)  →  tercero pinneado  →  parche shell
```

Regla: **no subir de camino** si el de abajo cierra el detalle. No instalar una extensión ajena por cada idea. Si dos nodos tienen que hablarse, es código nuestro.

## Arquitectura del sistema

```
                    ┌─────────────────────────┐
                    │  Skill OS UI/UX         │
                    │  (criterio + anti-list) │
                    └───────────┬─────────────┘
                                │
┌──────────────┐   inventario   ▼   aristas
│ Mapa GNOME   │ ─────────► Grafo ─────────► Cola topológica
└──────────────┘            │
                            ▼
                   Nodo ready (sin deps abiertas)
                            │
                            ▼
              ┌─────────────────────────────┐
              │ Loop de pulido de ESA tarea │
              │ implementa → evidencia →    │
              │ critica vs skill + vecinos  │
              │ → itera hasta DoD           │
              └─────────────────────────────┘
                            │
                            ▼
                   Nodo = polished
                   desbloquea dependientes
```

Cada nodo del grafo carga su propio contexto: qué hace la superficie, qué archivos la pintan, qué vecinos no se pueden romper, y cuál es el “done” visual/funcional.

## El entregable (no solo el plan)

El loop no “mejora GNOME en abstracto”. Escribe un **paquete clavado a GNOME 50** que se instala con un script:

```bash
./install.sh      # deps + overlay + extensiones + dconf + zsh/oh-my-posh
./uninstall.sh    # reverse con backup
```

Medido en esta máquina: **GNOME Shell 50.4**, Mutter 50.4, GTK 4.22, Libadwaita 1.9, Fedora 44, Wayland.

- Compatible con `50.x`. Abortar en 49 / 51.
- Todo user-space (`~/.config`, `~/.local`). Nada de reemplazar RPMs del shell.
- El agente escribe en `src/`; solo el `.sh` copia a home.

Detalle: [docs/06-paquete-e-instalador.md](docs/06-paquete-e-instalador.md).

## Lo que el loop SÍ puede hacer solo

- Tomar la siguiente tarea *ready*.
- Leer skill + ficha del nodo + vecinos.
- Aplicar el cambio en la capa correcta (theme / extensión / parche acotado).
- Sacar evidencia (screenshot before/after, CSS diff, nota de no-regresión).
- Autocriticar contra un checklist **escrito**, no contra “se ve lindo”.
- Iterar N veces hasta pasar o marcar `needs-human`.

## Lo que el loop NO puede hacer solo

- Decidir el gusto final (“esto me estresa”) sin que tú lo veas al menos en nodos grandes.
- Reescribir GNOME entero. El mapa es del **escritorio que usas**, no de los 200 módulos de GNOME.
- Ver el escritorio si no hay evidencia. Sin screenshot / sesión real, el pulido visual es inventado.
- Garantizar que un cambio de `gnome-shell` no rompa una extensión de terceros.

Por eso el automático tiene **frenos**: tope de iteraciones, gate humano en nodos `shell` / `mutter`, y “no romper vecinos” como check obligatorio.

## Fases

### Fase 0 — Fundación (ahora)

- Este plan.
- Spec de la skill.
- Mapa v0 (superficies reales, no wishlist infinita).
- Grafo v0 (capas + dependencias duras).
- Contrato del loop.

### Fase 1 — Skill + inventario vivo

- Crear `.cursor/skills/gnome-os-uiux/SKILL.md`.
- Fichas por nodo en `map/nodes/`.
- Grafo en `map/graph.md` (mermaid) + lista máquina-legible (`map/graph.json` cuando haga falta).

### Fase 2 — Primer corte vertical

Elegir **una franja** y llevarla a pulido real, para probar el loop:

1. Tokens (radio, sombra, blur, spacing).
2. Top bar + Quick Settings + OSD.
3. Overview (search, dash, app grid).

Si el loop no cierra esa franja con evidencia, no se escala al resto.

### Fase 3 — Microfunciones

Solo las que facilitan la vida **y** encajan en GNOME (no clones de macOS). Candidatas en el mapa.

### Fase 4 — Apps core

Files, Settings, Software, etc. Cada app es un subgrafo que hereda tokens ya pulidos.

### Fase 5 — Paquete instalable (en paralelo desde Fase 2)

`manifest/target.json`, `install.sh`, `uninstall.sh`, `src/`. Cada nodo `polished` aterriza en `src/` y el script tiene que poder instalarlo. Si no entra en el `.sh`, no está entregado.

## Criterio para decir “el sistema funciona”

El experimento de Fase 2 pasa si:

1. Hay un nodo `polished` con before/after.
2. Los vecinos del grafo no se degradaron (checklist de no-regresión).
3. Un humano (tú) no siente el “esto no está cerrado” en esa franja.
4. El agente no tocó una capa más profunda de la necesaria.

## Decisiones ya cerradas

- **Producto** = overlay GNOME 50 + `install.sh` / `uninstall.sh` (incluye zsh + Oh My Posh night-owl como en esta máquina; [docs/07-shell-zsh-ohmyposh.md](docs/07-shell-zsh-ohmyposh.md)).
- **Objetivo** = cierre nivel Apple en estética **y** microfunciones; construir vs reusar según [docs/08-objetivo-apple-y-criterio-build.md](docs/08-objetivo-apple-y-criterio-build.md).
- **Capa** = theme + código nuestro + terceros pinneados + dconf. No parchear RPMs.
- **Gate** = major 50. Otra major = otra rama, no un if dentro del CSS.
- El loop escribe `src/`; tú (o el tick) corre `./install.sh` para verlo.

Sigue abierto: ¿el primer overlay se prueba en esta sesión o en una anidada? Recomendación: backup + `uninstall.sh` listo antes de tocar el escritorio diario.

## Siguiente paso concreto

Cuando digas “vamos”, el orden es:

1. ~~Crear la skill~~ → `.cursor/skills/gnome-os-uiux/`.
2. Bajar el mapa v0 a fichas `map/nodes/*.md`.
3. Cerrar el grafo v0.
4. Armar 5–8 tareas de la franja top bar / overview.
5. Recién ahí encender el loop sobre la primera tarea.
