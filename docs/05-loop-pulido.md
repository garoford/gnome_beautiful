# Loop de pulido

Cursor ya tiene `/loop`: despierta al agente. Eso **no** es el diseñador. El diseñador es: skill + ficha del nodo + este contrato.

Idea que pediste, traducida a algo que no se descontrola:

> por cada tarea, un agente trabaja esa misma superficie hasta que esté pulida.

Sí. Un nodo por loop. El agente no salta a otra superficie porque “vió otra fealdad”. La anota en `inbox.md` y sigue.

## Contrato por tick

Al despertar, el agente hace **exactamente** esto:

1. Leer `map/queue.md` (o este archivo + nodos) y hallar la única tarea `in_progress`. Si no hay, promover la primera `ready`.
2. Leer skill `gnome-os-uiux` + ficha del nodo + vecinos `must_not_break`.
3. Si no hay before: capturar evidencia del estado actual y parar el tick (siguiente tick implementa). Así el before no se inventa.
4. Si hay before y no hay after: implementar el cambio mínimo en la capa permitida.
5. Capturar after (light + dark si el nodo es visual).
6. Llenar `critique-template.md`: pasa / falla cada ítem del DoD.
7. Si falla y `iter < max`: revertir lo que ensució vecinos, ajustar, no marcar polished.
8. Si pasa: `polished`, desbloquear hijos, escribir nota corta.
9. Si `iter == max` o hay duda de gusto / riesgo shell: `needs-human` y **no** seguir esa tarea.

## Qué usa el loop de Cursor

En esta máquina (IDE local), el loop es un wake por tiempo o por archivo.

Recomendación:

- **Wake por evento** (mejor): el agente se despierta cuando aparecen `evidence/<id>/after.png` o cuando cambia la ficha del nodo. Así no gasta ticks idle.
- **Wake por tiempo** (fallback): cada 10–15 min mientras una tarea está `in_progress`.
- Un solo loop: `loop-gnome-polish`. No un loop por nodo.

Prompt que debe llevar cada tick (estable):

```
Continúa gnome_beautiful.
Lee docs/05-loop-pulido.md y la skill gnome-os-uiux.
Toma la única tarea in_progress (o promociona la siguiente ready).
No cambies de nodo.
Implementa o critica según el contrato.
Actualiza la ficha y la cola.
Si needs-human, para el loop.
```

No se enciende el loop hasta que existan: skill, al menos 3 fichas mapeadas de la franja, y una tarea 001 `ready`.

## Evidencia (sin esto el pulido es fanfic)

El agente no puede “ver” GNOME si no le das ojos.

Opciones, de más real a menos:

1. **Sesión real / anidada**: screenshot de la superficie (gnome-screenshot, grim, o herramienta del propio GNOME). Mejor.
2. **GTK Inspector / stylesheet preview** para widgets libadwaita.
3. **Diff de CSS + captura de un widget de prueba** si el nodo es token.

Mínimo por tarea visual: 1 before, 1 after, mismo tamaño de ventana / misma escala.

Carpeta:

```
evidence/
  tok-space/
    before.png
    after.png
    critique.md
  sh-osd/
    before-vol.png
    after-vol.png
    ...
```

## “La IA mejora el aspecto visual al máximo”

“Al máximo” se define como **pasar el checklist**, no como “seguir hasta que el modelo se aburra”.

- Máximo de 5 iteraciones por nodo.
- Cada iteración tiene que decir *qué* ítem del DoD falló. Si la crítica es “se ve mejor”, no cuenta.
- Tú eres el juez final en nodos `shell` y en cualquier `fx-*`.
- Si un after empeora un vecino, esa iteración es fallo aunque el nodo se vea más lindo.

Eso es automático *con frenos*. Sin frenos, el loop redecora el overview cada tick y rompe search.

## Parar

Paras el loop si:

- un nodo queda `needs-human`;
- el escritorio diario se siente inestable;
- dos tareas quieren el mismo `shared_css`;
- tú dices stop.

Al parar: matar el PID del loop, no rearmar heartbeat, dejar la ficha como está.

## Relación con agentes

No hace falta un subagente distinto por tarea. El mismo agente, mismo chat/loop, una tarea. Si más adelante quieres paralelizar, solo nodos **sin** `shared_css` y de capas distintas (ej. ficha de `app-weather` mientras otro cierra `tok-icon` — y aun así es fácil pisarse). v0 = uno a la vez.

## Inbox

`inbox.md` (se crea en Fase 1):

- Fealdades vistas de reojo.
- Microfunciones nuevas.
- Vecinos que se sintieron peores.

El loop **no** las convierte en tareas. Eso se hace en un pase de grafo (humano o agente en modo plan), para no romper el orden topológico.

## Relación con el instalador

El after de una tarea no cuenta si el cambio vive solo en `~` y no en `src/`. El tick termina así:

1. Escribir / actualizar archivos en `src/`.
2. Si `install.sh` ya existe: `./install.sh --no-dnf` para aplicar en esta sesión.
3. Recién ahí screenshot y crítica.

El paquete está clavado a GNOME 50. Ver [06-paquete-e-instalador.md](06-paquete-e-instalador.md).
