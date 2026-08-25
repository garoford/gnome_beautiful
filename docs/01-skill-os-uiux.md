# Spec: skill `gnome-os-uiux`

Skill de proyecto. No existe una skill pública equivalente; esta es la que hay que escribir.

Ubicación: `.cursor/skills/gnome-os-uiux/` (creada).

Se carga cuando el agente pule una superficie de GNOME, propone microfunciones de escritorio, o corre el loop de una tarea.

## Qué tiene que saber la skill (y el modelo no sabe solo)

- GNOME HIG actual (GTK 4 + Libadwaita), no HIG de GNOME 2/3.
- Idioma visual Adwaita: header bars, boxed lists, toasts, status pages, accent, dark/light.
- Stack real: Mutter → gnome-shell → GTK/libadwaita → apps → theme/extensiones.
- Barra de calidad tipo Apple: detalle *y* microfunción cerrados, motion que explica, cero adorno. **No** semáforos, dock de macOS, menú global, ni glass por todos lados. **Sí** inventar o implementar el *momento* (undo, preview, OSD, cursor, drag).
- Criterio construir vs extensión ajena: [08-objetivo-apple-y-criterio-build.md](08-objetivo-apple-y-criterio-build.md). Si el nodo tiene vecinos o settings compartidos → código nuestro.
- Cómo verificar: evidencia visual + no-regresión de vecinos del grafo.

## Filosofía (va verbatim en la skill)

- GNOME ya es el producto. Nosotros cerramos detalles, no lo disfrazamos.
- Nativo sobre custom. Si Adwaita ya tiene el patrón, se usa.
- Calma, inevitable, humano. “Se siente obvio”, no “se ve fancy”.
- Preferir quitar ruido a añadir UI.
- Un detalle no está pulido si solo se ve bien en un screenshot estático: también tiene que sentirse bien al usarlo (hover, focus, reduce-motion, dark, high-contrast, hidpi).
- Si el cambio rompe un vecino del grafo, no está pulido.

## Instrucciones que la skill le da al agente

Al tomar una tarea:

1. Leer la ficha del nodo (`map/nodes/<id>.md`) y los vecinos `depends_on` / `unlocks` / `must_not_break`.
2. Identificar camino: `theme` | `ours-ext` | `ours-bin` | `third-party` | `patch`. Anotar `impl_reason`.
3. No subir de camino si el de abajo basta. No elegir `third-party` para algo que debe hablar con otro nodo.
4. Implementar el cambio que cierra el detalle (estético **o** microfunción), mínimo pero completo.
5. Producir evidencia: before/after + nota de motion + nota de accesibilidad.
6. Autocriticar con el checklist de abajo. Si falla, iterar. No marcar `polished`.
7. Actualizar el nodo y la cola.

## Checklist de pulido (definition of done)

Un nodo solo pasa a `polished` si:

- [ ] El propósito de la superficie sigue siendo el mismo (no se “rediseñó” de onda).
- [ ] Jerarquía por tamaño/peso/espacio, no por color gritando.
- [ ] Espaciado, radio, sombra y blur coinciden con los tokens del grafo (o el nodo *es* el token).
- [ ] Hover / focus / press / disabled existen y se sienten del mismo sistema.
- [ ] Light, dark y alto contraste no se rompen.
- [ ] Reduce motion tiene fallback (fade o corte, no animación a medias).
- [ ] Touch / mouse / teclado: el cambio no asume un solo input.
- [ ] Texto: labels cortos, verbos claros, sin jerga de desarrollador.
- [ ] Ningún vecino `must_not_break` cambió de comportamiento.
- [ ] Hay evidencia (screenshot o grabación corta) before/after.
- [ ] El camino de impl es el menos profundo que cierra el detalle *y* no rompe interconexión.
- [ ] Si es `third-party`: uuid pinneado + razón de no construirla. Si es `ours-*`: razón de no reusar.

## Anti-lista

- Copiar chrome de macOS o Windows 11.
- Gradientes fuertes, neon, vidrio en todo, bordes duros “para que se vea designed”.
- Animaciones que decoran en vez de explicar.
- Extensiones ajenas que pelean con el overview o traen su propio chrome/settings, o una extensión por cada idea del inbox.
- Parchear Mutter/GTK “porque sí”.
- Pulir una app core antes de que los tokens de esa franja estén `polished`.

## Archivos de la skill

```
.cursor/skills/gnome-os-uiux/
├── SKILL.md              # < 500 líneas: rol, flujo, checklist, anti-lista
├── hig-notes.md          # extracto operativo del HIG (patrones que sí usamos)
├── layers.md             # dónde se cambia cada tipo de cosa
└── critique-template.md  # plantilla de crítica para el loop
```

`SKILL.md` se mantiene flaco. El HIG completo no se pega: se linkea y se extrae solo lo que el agente necesita para no inventar patrones.

## Relación con skills que ya tienes

| Skill | Uso aquí |
| --- | --- |
| `apple-ui-designer` | No se invoca para diseñar GNOME. Como mucho, “calidad de detalle”. |
| `loop` | Reloj / wake. La skill de OS dice *qué* hacer en cada tick. |
| `create-skill` | Solo para escribir esta skill, no para pulir el escritorio. |

## Trigger

El agente debe leer esta skill cuando:

- el usuario habla de pulir GNOME / Adwaita / shell / overview / quick settings;
- corre el loop de una tarea de este repo;
- propone una microfunción de escritorio;
- critica before/after de una superficie del mapa.
