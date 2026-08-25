# HIG operativo (GNOME 50 / GTK 4 / Libadwaita)

Fuente: https://developer.gnome.org/hig/

No pegar el HIG. Esto es lo que el agente no debe inventar.

## Principios que sí usamos

- Una app (o una superficie) hace una cosa y se entiende sin manual.
- Anticipar: menos clics, menos “¿y ahora qué?”. Eso es microfunción, no más botones.
- Inclusión: teclado, alto contraste, reduce-motion, tamaños de blanco distintos.
- Header bar + contenido. No menú global. No titlebar de semáforos.

## Patrones Adwaita (usar, no clonar de otro OS)

| Necesitas | Usar |
| --- | --- |
| Navegación de app | Header bar, split view / sidebar, view switcher |
| Preferencias | Boxed lists, switches, rows con subtitle |
| Feedback ligero | Toast (`AdwToast`). Undo vive aquí si hay undo. |
| Vacío / error / permiso | Status page (`AdwStatusPage`) + una acción |
| Confirmar destructivo | Message dialog, verbo claro, destructive |
| Aviso persistente in-app | Banner, no un toast eterno |
| About | `AdwAboutDialog` |
| Estrecho / móvil | Adaptive: dialog → bottom sheet, no layout roto |

## Color y énfasis

- Accent del sistema. Destructive = rojo del theme, no un rojo inventado.
- Jerarquía por peso/tamaño/espacio. El color no grita.
- Dark/light son el mismo diseño, no dos productos.

## Texto

- Verbos en botones (“Borrar”, no “OK”).
- Una línea de subtitle en filas de settings.
- Sin jerga ( Mutter, CSS, uuid ) en UI visible.

## Input

- Todo alcanzable por teclado. Focus visible.
- Hit target cómodo (no iconos de 12px clicables).
- Gestos del shell (overview, workspace) no se pisan con una extensión nuestra.

## Motion (oficio, valores por defecto)

Alinear con `tok-motion` cuando exista. Hasta entonces:

- Motion **explica** (entra/sale, de dónde viene el panel). No decora.
- Curva de salida más que bounce. Si dudas: fade corto o corte en reduce-motion.
- Interruptible: un segundo gesto no deja la animación a medias.
- OSD / toast: fade predecible, no tapar el sujeto (si tapa, es nodo `fx-*`, no “motion más largo”).

## Oficio visual (traducido a escritorio)

No son recetas web. Son checks contra Adwaita:

- **Radio concéntrico:** radio exterior ≈ interior + padding. Popover, thumb, OSD y ventana no llevan radios de mundos distintos.
- **Alineación óptica:** iconos symbolic en top bar / QS; si el geometría “centrado” se ve torcido, se nugde 1–2 px.
- **Elevación:** una familia de sombra/blur/dim (`tok-elevation`). No una sombra distinta por widget.
- **Press:** feedback de press/active existe; no hace falta scale de marketing si Adwaita ya hunde el botón.
- **Estados:** idle, hover, focus, press, disabled, empty, error. Si falta uno, no está cerrado.

## Overview vs “dock”

El modelo GNOME es overview (buscar, ventanas, workspaces). No sustituirlo por un dock eterno estilo macOS salvo que un nodo lo pida *y* el humano lo acepte. Dash = lanzador en el overview, no Mission Control clone.

## Microfunción (el momento)

Traducir trabajo, no nombre de feature:

| Momento | Dirección GNOME |
| --- | --- |
| Sé qué va a pasar al tilear | Preview / ghost, no Stage Manager |
| Puedo deshacer | Toast + acción, no modal |
| Encuentro el cursor | Hint breve, no efecto de marketing |
| El aviso no tapa lo que miro | OSD/toast anclado o que cede |
| El vacío dice el siguiente paso | Status page, no ilustración decorativa |
