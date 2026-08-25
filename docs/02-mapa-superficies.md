# Mapa de superficies GNOME (v0)

Inventario de lo que se *ve* y se *usa*. No es la lista de 200 módulos de GNOME. Es el escritorio físico.

Cada ítem será un nodo en [03-grafo-dependencias.md](03-grafo-dependencias.md) y, en Fase 1, una ficha en `map/nodes/<id>.md`.

Estados posibles de un nodo: `unmapped` → `mapped` → `ready` → `in_progress` → `polished` | `needs-human` | `wont-do`.

## Cómo se mapea (para no inventar)

Para cada superficie la ficha debe responder:

1. **Qué es** — una frase de usuario, no de código.
2. **Qué hace** — la función real (buscar, cambiar volumen, cambiar workspace).
3. **Dónde vive** — `gnome-shell`, `libadwaita`, app, extensión, theme.
4. **Archivos típicos** — css/js/c que la pintan (se llena al mapear de verdad, no de memoria).
5. **Estados** — idle, hover, open, empty, error, reduce-motion, dark.
6. **Microhuecos** — detalle estético o función pequeña que falta y facilitaría la vida.
7. **Vecinos** — qué no se puede romper.

Fuente de verdad visual: tu sesión Fedora + GNOME HIG. El mapa se corrige con screenshots, no con nostalgia de macOS.

---

## Capa 0 — Tokens (el suelo)

Si esto queda mal, *todo* lo de arriba queda mal.

| ID | Superficie | Qué pule |
| --- | --- | --- |
| `tok-color` | Paleta Adwaita + accent | Fondos, texto, accent, destructive, success |
| `tok-type` | Tipografía (Cantarell / Inter) | Tamaños, peso, tracking, labels vs titles |
| `tok-space` | Espaciado | 6/12/18… ritmo entre shell y apps |
| `tok-radius` | Radios | Popovers, ventanas, thumbs, OSD |
| `tok-elevation` | Sombra / blur / dim | Menús, overview, diálogos, dash |
| `tok-motion` | Curvas y duraciones | Workspace, overview, toast, OSD |
| `tok-icon` | Iconografía Adwaita | Tamaño, stroke, symbolic vs full-color |
| `tok-pointer` | Cursor + hit targets | Precisión, resize, grab |

## Capa 1 — Mutter (compositor)

| ID | Superficie | Función | Microhuecos típicos |
| --- | --- | --- | --- |
| `wm-shadow` | Sombra de ventana | Separar ventana del fondo | Sombra distinta en tiled / maximized |
| `wm-round` | Esquinas de ventana | Continuidad con CSD | Radio ≠ popovers de libadwaita |
| `wm-tile` | Tile / maximize | Partir pantalla | Preview al arrastrar a borde (macOS lo tiene cerrado; GNOME a veces se siente crudo) |
| `wm-workspace` | Cambio de workspace | Cambiar contexto | Motion y “a dónde fui” |
| `wm-overview-anim` | Entrada/salida overview | Orientar | Timing vs dash/search |
| `wm-focus` | Focus / dim | Saber qué está activa | Atención al monitor correcto |

## Capa 2 — Shell chrome (gnome-shell)

Esto es “el sistema operativo” para el usuario.

| ID | Superficie | Función | Microhuecos típicos |
| --- | --- | --- | --- |
| `sh-topbar` | Barra superior | Reloj, estado, Activities | Densidad, iconos de bandeja, spacing vs clock |
| `sh-activities` | Botón Activities | Entrar al overview | Hot corner: feedback, accidental trigger |
| `sh-clock` | Reloj / fecha | Tiempo + abrir bandeja | Alineación, peso, locale |
| `sh-status` | Indicadores (red, batt, vol) | Estado del hardware | Iconos que “saltan”, spacing irregular |
| `sh-quicksettings` | Quick Settings | Wifi, bt, dark, night light… | Filas, sliders, chevron a subpáginas |
| `sh-calendar` | Calendario + notificaciones | Agenda + inbox | Vacío, agrupación, acciones |
| `sh-osd` | OSD vol / brillo / caps | Feedback inmediato | Posición, tamaño, fade, no tapar contenido |
| `sh-notify-banner` | Banner de notificación | Aviso sin robar foco | Agrupar, acciones, timeout |
| `sh-notify-list` | Lista en bandeja | Revisar después | Empty state, clear all, unread |
| `sh-overview` | Overview | Encontrar ventana / app / ws | Composición general |
| `sh-search` | Búsqueda del overview | Spotlight de GNOME | Resultados, teclado, categorías |
| `sh-dash` | Dash | Apps frecuentes + running | Tamaño, running dots, drag |
| `sh-appgrid` | Rejilla de apps | Lanzar / folders | Icon size, folders, pages |
| `sh-appfolder` | Folder de apps | Agrupar | Apertura, nombre, drop |
| `sh-alttab` | App / window switcher | Cambiar rápido | Preview, orden, teclado |
| `sh-workspace-thumb` | Thumbs de workspace | Elegir contexto | Tamaño, dnd de ventanas |
| `sh-screenshot` | UI de captura | Recorte / pantalla / ventana | Handles, atajos, delay |
| `sh-screencast` | Grabación | Grabar pantalla | Indicador, parar |
| `sh-lock` | Lock screen | Bloquear / desbloquear | Reloj, notifs, blur |
| `sh-gdm` | Login (GDM) | Entrar a la sesión | Debe sentirse del mismo sistema |
| `sh-osk` | Teclado en pantalla | Input táctil | No tapa el campo, anclaje |
| `sh-looking-glass` | Looking Glass | Debug | Fuera de alcance de pulido estético |

## Capa 3 — Toolkit (GTK 4 + Libadwaita)

El idioma que hablan las apps. Pulirlo una vez beneficia a todas.

| ID | Superficie | Función |
| --- | --- | --- |
| `tk-headerbar` | Header bar / toolbar | Título, back, acciones |
| `tk-sidebar` | Sidebar / split view | Navegación de app |
| `tk-boxedlist` | Boxed list | Preferencias, filas |
| `tk-viewswitch` | View switcher | Cambiar secciones |
| `tk-toast` | Toast | Undo / confirmación ligera |
| `tk-dialog` | Diálogos / message | Confirmar, alertar |
| `tk-about` | About window | Identidad de app |
| `tk-entry` | Campos | Buscar, forms |
| `tk-switch` | Switches / checks | Preferencias binarias |
| `tk-slider` | Scales | Volumen in-app, etc. |
| `tk-menu` | Menús / popovers | Acciones secundarias |
| `tk-tab` | Tabs / tab overview | Multi-documento |
| `tk-banner` | Banner in-app | Aviso persistente |
| `tk-statuspage` | Status page | Vacío / error / permisos |
| `tk-sheet` | Dialog adaptativo | Mobile/narrow |

## Capa 4 — Apps core (subgrafos)

Cada app hereda tokens + toolkit. No se pulen hasta que su franja de toolkit esté `ready`/`polished`.

Prioridad v0 (las que más se ven):

| ID | App | Por qué primero |
| --- | --- | --- |
| `app-files` | Files (Nautilus) | Archivos todo el día |
| `app-settings` | Settings | Cara “del sistema” |
| `app-software` | Software | Instalar, se siente tienda |
| `app-editor` | Text Editor | Documento simple |
| `app-console` | Console / Terminal | Dev, pero muy visible |
| `app-calendar` | Calendar | Liga con `sh-calendar` |

El resto (Web, Maps, Weather, Image Viewer, etc.) se añade cuando el loop de la franja shell+toolkit ya funciona.

## Capa 5 — Microfunciones (el otro medio objetivo)

No son pantallas: son momentos de uso que macOS suele tener **cerrados**. Esto no es extra: es la mitad del producto. Solo entran al grafo si:

- tienen un usuario-frase claro;
- no pelean con el modelo GNOME (overview > dock eterno, workspaces > Stage Manager);
- se puede elegir camino: theme, **extensión/binario nuestro**, tercero pinneado, o (raro) parche.

Inventar está bien. “Ya hay una extensión” no basta para no construir: si tiene que hablar con otro nodo, es nuestra. Criterio: [08-objetivo-apple-y-criterio-build.md](08-objetivo-apple-y-criterio-build.md).

Candidatas (aún no comprometidas):

| ID | Idea | Por qué ayudaría | Riesgo |
| --- | --- | --- | --- |
| `fx-tile-preview` | Ghost al tilear a borde | Sabes qué va a pasar | Mutter / shell |
| `fx-toast-undo` | Undo real en más sitios | Quita miedo a borrar | App por app |
| `fx-osd-anchor` | OSD que no tapa el sujeto | Volumen sobre video | Shell |
| `fx-qs-subpage` | Subpáginas QS más obvias | Wifi/bt menos ciego | Shell |
| `fx-search-recents` | Recientes más inteligentes en overview | Menos teclas | Search providers |
| `fx-focus-display` | Focus sigue al monitor activo | Multi-monitor | Mutter |
| `fx-shake-pointer` | Localizar cursor | Hidpi / muchos monitores | Shell / mutter |
| `fx-empty-states` | Vacíos con siguiente acción | Settings, Files, notifs | Toolkit + apps |
| `fx-drag-hint` | Hint al arrastrar ventana/archivo | Menos “¿ya lo solté?” | Shell + Files |
| `fx-nightlight-ease` | Transición night light suave | Menos golpe de color | Settings / mutter |

Fuera de alcance a propósito (disfrazan GNOME):

- Dock estilo macOS con magnificación.
- Semáforos rojos/amarillos/verdes.
- Menú global.
- Stage Manager clone.
- Theme “macOS Big Sur para GNOME”.

## Cómo se llena el mapa de verdad (Fase 1)

No se completa este archivo de memoria. El agente (o tú) hace:

1. Recorre el escritorio: top bar → QS → overview → una app libadwaita → Settings.
2. Por cada superficie, screenshot + 5 líneas de ficha.
3. Anota el CSS/JS real (`gnome-shell/data/theme`, Adwaita, extensión).
4. Solo entonces el nodo pasa de `unmapped` a `mapped`.

El mapa v0 de arriba es el **esqueleto**, no el inventario final.
