# Grafo de dependencias (v0)

Por qué grafo y no lista: pulir el dash sin tokens de elevation hace un dash “bonito” que no coincide con popovers ni OSD. Pulir Files antes que boxed lists / status pages duplica trabajo y crea un Files especialito.

## Reglas del grafo

- Flecha `A → B` significa **B depende de A**. A se pule antes. B no está `ready` mientras A no esté `polished` o `wont-do`.
- Un nodo puede tener varios padres. Todos los padres deben estar cerrados.
- `must_not_break` no es dependencia de orden: es contrato. Al pulir A se re-verifican esos nodos.
- Si dos nodos se tocan el mismo CSS, son **el mismo componente** o hay que partir el archivo en el grafo (anotar `shared_css`).
- Ciclos están prohibidos. Si aparece un ciclo, se extrae un token compartido.

## Capas (orden macro)

```mermaid
flowchart TB
  tokens[Capa 0 Tokens]
  mutter[Capa 1 Mutter]
  shell[Capa 2 Shell]
  toolkit[Capa 3 Toolkit]
  apps[Capa 4 Apps]
  fx[Capa 5 Microfunciones]

  tokens --> mutter
  tokens --> shell
  tokens --> toolkit
  mutter --> shell
  toolkit --> apps
  tokens --> fx
  shell --> fx
  toolkit --> fx
  apps --> fx
```

Tokens primero siempre. Microfunciones al final de su franja, no al principio.

## Tokens → todo

```mermaid
flowchart LR
  C[tok-color] --> T[tok-type]
  S[tok-space] --> R[tok-radius]
  R --> E[tok-elevation]
  M[tok-motion]
  I[tok-icon]
  P[tok-pointer]

  C --> shellChrome
  S --> shellChrome
  E --> shellChrome
  M --> shellChrome
  I --> shellChrome

  C --> tk
  S --> tk
  R --> tk
  E --> tk
  T --> tk

  shellChrome[Shell chrome]
  tk[Toolkit]
```

`tok-motion` alimenta overview, workspace, OSD, toasts. Si cambias duraciones en el dash y no en el overview, se siente barato.

## Shell: franja de Fase 2

Esta es la franja con la que se prueba el loop. Orden de pulido de izquierda a derecha, arriba hacia abajo.

```mermaid
flowchart TB
  subgraph tokens_ready [Tokens de franja]
    space[tok-space]
    radius[tok-radius]
    elev[tok-elevation]
    motion[tok-motion]
    icon[tok-icon]
  end

  space --> topbar
  icon --> topbar
  radius --> qs
  elev --> qs
  topbar[sh-topbar] --> clock[sh-clock]
  topbar --> status[sh-status]
  topbar --> activities[sh-activities]
  clock --> cal[sh-calendar]
  status --> qs[sh-quicksettings]
  elev --> osd[sh-osd]
  motion --> osd
  qs --> osd

  motion --> overview[sh-overview]
  elev --> overview
  overview --> search[sh-search]
  overview --> dash[sh-dash]
  overview --> grid[sh-appgrid]
  overview --> wst[sh-workspace-thumb]
  grid --> folder[sh-appfolder]
  dash --> alttab[sh-alttab]
```

Lectura: no se pule `sh-dash` si `sh-overview` y `tok-elevation` / `tok-motion` no están cerrados. No se pule `sh-quicksettings` si `sh-status` y radios/elevation siguen abiertos.

## Contratos “must not break”

Al tocar un nodo, el agente reabre visualmente estos vecinos aunque no sean padres:

| Al pulir | No romper |
| --- | --- |
| `tok-radius` | ventanas CSD, popovers, OSD, thumbs |
| `tok-elevation` | menús, overview dim, lock blur, diálogos |
| `sh-topbar` | clock alignment, tray icons, Activities hit target |
| `sh-quicksettings` | sliders de vol/brillo, night light, airplane, a11y |
| `sh-overview` | search focus, dash, workspaces, gestos |
| `sh-search` | providers de Settings/Files/apps, teclado |
| `sh-osd` | volumen de apps, mic mute, caps, brightness |
| `tk-headerbar` | adaptive (narrow), about, menus |
| `app-files` | drag a dash / overview, open-with |
| `sh-calendar` | `app-calendar` (misma fuente de eventos) |

## Toolkit → apps

```mermaid
flowchart LR
  header[tk-headerbar] --> files[app-files]
  sidebar[tk-sidebar] --> files
  status[tk-statuspage] --> files
  boxed[tk-boxedlist] --> settings[app-settings]
  header --> settings
  toast[tk-toast] --> files
  toast --> settings
  boxed --> software[app-software]
  status --> software
```

Una app no entra a `ready` si los widgets que *de verdad usa* siguen `mapped` sin pulir. No hay que pulir *todo* el toolkit para empezar Files: solo header, sidebar, toast, status page.

## Microfunciones enganchadas

```mermaid
flowchart LR
  tile[wm-tile] --> tileprev[fx-tile-preview]
  osd[sh-osd] --> osdanchor[fx-osd-anchor]
  qs[sh-quicksettings] --> qssub[fx-qs-subpage]
  search[sh-search] --> recents[fx-search-recents]
  toast[tk-toast] --> undo[fx-toast-undo]
  files[app-files] --> undo
  notify[sh-notify-list] --> empty[fx-empty-states]
  status[tk-statuspage] --> empty
```

Una microfunción es un nodo hijo. Si el padre estético no está pulido, la función nueva se ve “añadida encima”.

## Cómo se vuelve máquina-legible (Fase 1)

`map/graph.json` (esquema):

```json
{
  "id": "sh-dash",
  "layer": "shell",
  "status": "mapped",
  "depends_on": ["sh-overview", "tok-elevation", "tok-motion", "tok-icon"],
  "unlocks": ["sh-alttab"],
  "must_not_break": ["sh-overview", "sh-appgrid", "sh-search"],
  "shared_css": ["gnome-shell-sass/widgets/_dash.scss"],
  "node_file": "map/nodes/sh-dash.md"
}
```

La cola ([04-tareas.md](04-tareas.md)) es un sort topológico de los nodos `mapped` cuyos `depends_on` están `polished` o `wont-do`.
