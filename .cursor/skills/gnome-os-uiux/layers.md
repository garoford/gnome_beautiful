# Dónde se cambia cada cosa

GNOME 50. Target: `manifest/target.json`. Overlay user-space. El agente escribe en `src/`.

## Stack

```
Mutter (compositor)
  → gnome-shell (chrome)
    → GTK 4 + libadwaita (idioma de apps)
      → apps core
theme / dconf / extensiones / bins nuestros  (esta capa es el producto)
```

## Por tipo de nodo

| Prefijo | Qué es | Dónde tocar primero |
| --- | --- | --- |
| `tok-*` | Color, type, space, radius, elevation, motion, icon, pointer | `src/gtk/`, `src/shell-theme/` |
| `wm-*` | Sombra ventana, tile, workspace, focus | Theme; `ours-ext` si es preview/hint; `patch` solo si no hay API |
| `sh-*` | Top bar, QS, OSD, overview, search, dash, lock… | `src/shell-theme/` luego `src/extensions/` |
| `tk-*` | Headerbar, boxed list, toast, dialog, status page | `src/gtk/` (libadwaita). No reinventar el widget. |
| `app-*` | Files, Settings, Software… | Hereda tokens + toolkit. CSS de app o `ours-*` puntual. |
| `fx-*` | Microfunción (momento) | Ver camino en SKILL.md. Suele ser `ours-ext` / `ours-bin`. |

## Destinos al instalar

| Capa | Destino en home |
| --- | --- |
| GTK / libadwaita | `~/.config/gtk-4.0/gtk.css` |
| Shell theme | `~/.local/share/themes/gnome-beautiful/` o CSS de nuestra extensión |
| Extensiones | `~/.local/share/gnome-shell/extensions/<uuid>/` (`shell-version`: `["50"]`) |
| Helpers | `~/.local/bin/` |
| dconf | Solo keys listadas en `src/dconf/` |

## Shared CSS

Si dos nodos listan el mismo `shared_css`, **una** `in_progress`. No dos agentes en el mismo SCSS.

## Este escritorio

La máquina de desarrollo usa Dash to Panel y otras extensiones. El overlay **no asume** que hay que clonarlas. Un nodo que pelee con el panel de esta sesión: anotar en la ficha y `must_not_break` explícito. Decidir vainilla vs setup local es del plan, no se improvisa en el tick.

## Recarga

Wayland: no hay `Alt+F2 r`. Theme GTK = apps nuevas. Shell = logout o `gnome-extensions` disable/enable de la nuestra. No recargar el shell a ciegas en la sesión diaria sin backup.
