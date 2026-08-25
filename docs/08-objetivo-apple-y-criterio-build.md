# Objetivo: detalles nivel Apple (estética + microfunciones)

El listón no es “GNOME un poco más bonito”. Es **el mismo tipo de cierre que tiene macOS**: cada gesto, cada borde, cada vacío, cada feedback pequeño se siente terminado.

Eso incluye **microfunciones**, no solo CSS. Si macOS cierra un momento del uso y GNOME lo deja a medias, ese hueco entra al grafo. Se traduce el *trabajo del usuario*, no el chrome (nada de semáforos, dock magnificado, menú global, Stage Manager clone, theme “Big Sur”).

Inventar está permitido. Reusar una extensión existente también. Crear un programa propio también. **La default no es instalar 12 extensiones de extensions.gnome.org.**

## Dos barras, no una

| | Qué significa “estilo Apple” | Qué no significa |
| --- | --- | --- |
| Estética | Radio, sombra, blur, motion, hover, empty states, consistencia entre shell y apps | Pintar GNOME como macOS |
| Microfunción | El sistema anticipa el siguiente paso (preview al tilear, undo, OSD que no tapa, cursor que se encuentra, drag con hint) | Clonar el nombre y la UI de una feature de Apple |

Una microfunción no está `polished` si “se puede hacer”. Está pulida si se siente inevitable y habla el mismo idioma que el resto del overlay (tokens, atajos, toasts, motion).

## Cómo se implementa (cuatro caminos)

De más integrado a más suelto:

1. **Token / theme / dconf** — si un CSS o una key cierra el detalle, eso es todo.
2. **Código nuestro en este repo** — extensión `gnome-beautiful.*`, helper en `src/bin/`, o app libadwaita chica. Preferido cuando varias superficies tienen que hablarse.
3. **Extensión o programa de terceros** — solo si pasa el filtro de abajo.
4. **Parche a gnome-shell / Mutter** — último recurso, y no entra al `.sh` hasta que exista camino user-space.

El loop elige camino **por nodo**, lo escribe en la ficha (`impl: ours-ext | ours-bin | third-party | theme | patch`) y no lo cambia a mitad de franja sin reabrir el grafo.

## Criterio: ¿la hacemos nosotros o la pegamos?

Preguntas, en este orden. La primera “sí” que cierre el caso gana.

1. **¿Varios nodos dependen del mismo comportamiento?** → **Nuestra.** Un undo, un toast, un preview de tile, un “dónde está el cursor” tienen que compartir motion/tokens/atajos. Tres extensiones distintas = tres islas.
2. **¿La extensión ajena trae su propia UI, settings o chrome?** → **Nuestra**, o se usa *solo el motor* si se puede apagar su cara. No queremos un panel de preferencias zombie por feature.
3. **¿Está mantenida para GNOME 50, sin parche sucio, licencia ok?** Si no → **Nuestra** o `wont-do`.
4. **¿Hace una sola cosa y no pelea con overview / Dash to Panel / nuestras keys?** → se puede **reusar**, pinned a versión, instalada por el `.sh` (no “activa lo que haya en EGO”).
5. **¿Reimplementarla es un proyecto de meses para un 5 % de ganancia?** → **Reusar** (o recortar el nodo). Eficiencia también es no reescribir Mutter.
6. **¿Dos o más extensiones ajenas se tendrían que coordinar?** → **Nuestra.** La interconexión es el motivo #1 para construir.

Regla corta para el agente:

> Si va a vivir en el grafo y tocar a un vecino, es código nuestro.  
> Si es un bloque aislado, resuelto y estable, se puede pinnear un tercero.

“Eficiencia” aquí no es “la que se instala en 10 segundos”. Es: un proceso, un settings schema, un set de tokens, un `install.sh` que entiende todo. Doce extensiones “que ya existen” son baratas el día 1 y caras el día que GNOME 50.5 rompe tres de ellas y no se hablan entre sí.

## Qué puede ser “nuestro”

| Tipo | Dónde vive | Ejemplos |
| --- | --- | --- |
| Extensión shell | `src/extensions/<uuid>/` | tile preview, shake-pointer, OSD anchor, drag hints |
| Helper / daemon | `src/bin/` | algo que observe ventanas o GameMode y hable con la extensión |
| App chica | `src/apps/` | solo si la microfunción *es* una app (libadwaita). Casi nunca. |
| Theme | `src/gtk/`, `src/shell-theme/` | tokens, no features |

Una extensión nuestra puede agrupar **varios nodos hermanos** (p. ej. `gnome-beautiful@…` con módulos tile + osd + pointer) para no tener 15 uuids. El grafo sigue siendo por función; el empaquetado es por cohesión.

Terceros se listan en `manifest/third-party.json`: uuid, versión pinneada, por qué no la hicimos nosotros, qué nodos cubre, qué pasa si desaparece.

## Inventar

Sí. Si el hueco no existe en GNOME ni en EGO, se diseña el comportamiento (frase de usuario + estados + vecinos) y se implementa. La inspiración puede ser macOS, iPad, o nada: el filtro es “¿cierra un detalle real del uso diario?” no “¿lo tiene Apple?”.

Inventar no es añadir un widget. Es cerrar un momento (encontrar el cursor, saber qué va a pasar al soltar, deshacer lo que acabas de hacer).

## Anti-lista (sigue en pie)

Disfraz:

- Semáforos, menú global, dock magnificado, Stage Manager, theme WhiteSur/Big Sur.

Mala ingeniería:

- Instalar una extensión por cada idea del inbox.
- “Ya existe en EGO” como único argumento para no construir.
- Reescribir una extensión madura y aburrida (p. ej. user-themes) “por control”.
- Un daemon que pelea con Mutter cuando bastaba CSS.

## Cómo entra esto al loop

En cada ficha `fx-*` (y en cualquier nodo que no sea token puro):

```markdown
impl: ours-ext | ours-bin | third-party | theme | patch
impl_reason: una frase (interconexión / pin / costo)
must_share: [tok-motion, tk-toast]   # por qué “ours”
```

Si el agente elige `third-party` sin `impl_reason`, la crítica falla. Si elige `ours-*` para algo que ya cubre una dep pinneada y no toca vecinos, también falla (sobreingeniería).
