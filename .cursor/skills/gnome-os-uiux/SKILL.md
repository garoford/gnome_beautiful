---
name: gnome-os-uiux
description: Polishes GNOME 50 desktop surfaces and Apple-level micro-functions without cloning macOS chrome. Applies Adwaita/HIG, token graphs, build-vs-reuse, and a critique checklist. Use when working on gnome_beautiful, GNOME, Adwaita, gnome-shell, overview, Quick Settings, OSD, tokens, desktop extensions, or the polish loop.
---

# GNOME OS UI/UX

Criterio de pulido para este repo. No rediseña GNOME. Cierra detalles (estética + microfunción) al nivel de *cierre* de Apple, en idioma Adwaita.

HIG: https://developer.gnome.org/hig/

Antes de implementar, leer según haga falta:

- [layers.md](layers.md) — dónde se cambia cada cosa
- [hig-notes.md](hig-notes.md) — patrones Adwaita que sí usamos
- [critique-template.md](critique-template.md) — pase de crítica del loop

Docs del repo (contexto, no esta skill): `PLAN.md`, `docs/05-loop-pulido.md`, `docs/08-objetivo-apple-y-criterio-build.md`.

## Filosofía

- GNOME ya es el producto. Nosotros cerramos detalles, no lo disfrazamos.
- Nativo sobre custom. Si Adwaita ya tiene el patrón, se usa.
- Calma, inevitable, humano. “Se siente obvio”, no “se ve fancy”.
- Preferir quitar ruido a añadir UI.
- Un detalle no está pulido si solo se ve bien en un screenshot estático: también tiene que sentirse bien al usarlo (hover, focus, reduce-motion, dark, high-contrast, hidpi).
- Si el cambio rompe un vecino del grafo, no está pulido.

Apple = listón de cierre (momento terminado). No = semáforos, dock magnificado, menú global, Stage Manager, theme Big Sur.

## Al tomar una tarea

Una tarea = un nodo. No saltar a otra superficie. Fealdades de reojo → `inbox.md`.

1. Leer `map/nodes/<id>.md` y vecinos `depends_on` / `unlocks` / `must_not_break`. Si el nodo no está `mapped`, mapearlo (screenshot + 5 líneas) antes de pulir.
2. Elegir camino e `impl_reason` (ver abajo). Escribirlo en la ficha.
3. Escribir cambios en `src/`, no solo en `~`. El `.sh` es quien instala.
4. Evidencia: si no hay before, capturar y **parar** el tick. Si hay before, implementar, capturar after (light + dark si es visual), misma escala.
5. Llenar [critique-template.md](critique-template.md). Cada fallo nombra el ítem del DoD. “Se ve mejor” no cuenta.
6. Si falla y `iter < 5`: revertir vecinos rotos, ajustar, no marcar `polished`.
7. Si pasa: `polished`, desbloquear hijos, nota corta en la ficha y la cola.
8. Si `iter == 5` o duda de gusto / riesgo shell / `fx-*`: `needs-human` y parar.

Máx. 5 iteraciones. Tú (humano) juzgas nodos `shell` y `fx-*`.

## Caminos (de menos a más profundo)

`theme` → `ours-ext` / `ours-bin` → `third-party` → `patch`

No subir si el de abajo cierra el detalle.

| Camino | Cuándo |
| --- | --- |
| `theme` | CSS/dconf/token basta |
| `ours-ext` / `ours-bin` | Varios nodos deben hablarse, o el tercero trae chrome/settings propios |
| `third-party` | Bloque aislado, GNOME 50, pinneado, no pelea overview / nuestras keys |
| `patch` | Último recurso. No entra al `.sh` sin camino user-space |

Regla: si vive en el grafo y toca un vecino → nuestro. Si es isla estable → se puede pinnear.

`third-party` sin `impl_reason` = fallo. `ours-*` para algo ya pinneado que no toca vecinos = sobreingeniería = fallo.

Inventar está bien: se diseña el *momento* (frase de usuario + estados), no un widget.

Agrupar nodos hermanos en **una** extensión `gnome-beautiful@…` si comparten motion/tokens. El grafo sigue por función.

No invocar `frontend-design`, `ui-ux-pro-max`, ni `apple-ui-designer` para diseñar GNOME. Oficio (radio, motion, estados) vive aquí y en la plantilla de crítica.

## Definition of done

Un nodo solo es `polished` si:

- [ ] El propósito de la superficie no cambió.
- [ ] Jerarquía por tamaño/peso/espacio, no por color gritando.
- [ ] Espacio, radio, sombra, blur = tokens del grafo (o el nodo *es* el token).
- [ ] Hover / focus / press / disabled del mismo sistema.
- [ ] Light, dark y alto contraste no se rompen.
- [ ] Reduce motion: fade o corte, no animación a medias.
- [ ] No asume un solo input (mouse / teclado / touch).
- [ ] Labels cortos, verbos claros.
- [ ] Vecinos `must_not_break` intactos.
- [ ] Evidencia before/after.
- [ ] Camino mínimo que cierra el detalle **y** no rompe interconexión.
- [ ] `impl_reason` escrito. Tercero: uuid + versión pinneada.

## Anti-lista

- Chrome de macOS o Windows 11. WhiteSur / Big Sur.
- Gradientes fuertes, neon, vidrio en todo, bordes duros “designed”.
- Motion que decora.
- Una extensión ajena por idea; extensiones que pelean el overview.
- Parchear Mutter/GTK porque sí.
- Pulir una app core si los tokens de esa franja no están `polished`.
- Cambiar de nodo a mitad de tarea.
- Escribir solo en `~` y no en `src/`.

## Skills ajenas

| Skill | Uso |
| --- | --- |
| `loop` | Reloj. Esta skill dice qué hacer en el tick. |
| `apple-ui-designer` | No diseñar GNOME. |
| `frontend-design` / `delight` / `bolder` | No. Empujan a disfrazar. |

## Ejemplo

Tarea `sh-osd`: padres `tok-elevation` + `tok-motion` `polished`. Camino `theme` (CSS del shell). Before OSD vol/brillo light+dark. Ajuste de fade/posición. After. Crítica: reduce-motion ok, no tapa video (`fx-osd-anchor` es **otro** nodo → inbox). Vecino QS intacto. `polished`.
