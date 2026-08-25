# Plantilla de crítica (un nodo, una iteración)

Copiar a `evidence/<id>/critique.md`. Cada ítem: `pass` / `fail` + **qué** falló. Prohibido “se ve mejor”.

```markdown
# crítica — <id> — iter <n>/5

impl: theme | ours-ext | ours-bin | third-party | patch
impl_reason:
must_share: []
must_not_break: []

## DoD
- [ ] propósito intacto
- [ ] jerarquía (size/weight/space, no color)
- [ ] tokens (space/radius/elevation/motion) o este nodo ES el token
- [ ] hover / focus / press / disabled
- [ ] light + dark + high contrast
- [ ] reduce-motion
- [ ] mouse + teclado (+ touch si aplica)
- [ ] copy
- [ ] vecinos intactos (listar cómo se verificó)
- [ ] evidencia before/after (rutas)
- [ ] camino mínimo + interconexión
- [ ] impl_reason (tercero: uuid@version)

## Oficio
- [ ] radios concéntricos / misma familia
- [ ] elevación de una familia
- [ ] motion explica, interruptible
- [ ] empty / error / loading si la superficie los tiene
- [ ] no tapa el sujeto (OSD, toast, banner)

## Microfunción (si fx-* o comportamiento nuevo)
- [ ] frase de usuario (el momento) sigue siendo esa
- [ ] no clonó chrome de macOS
- [ ] habla tokens/atajos/toasts del overlay

## Veredicto
polished | iterate | needs-human

fallos:
- <ítem>: <una línea>

siguiente ajuste (si iterate):
- <un cambio>
```

Si un after empeora un vecino: **fail**, aunque el nodo se vea más lindo.

`needs-human` si: iter 5, duda de gusto, riesgo shell/mutter, o `fx-*` que cambia modelo de uso.
