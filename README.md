# gnome_beautiful

Overlay de pulido para **GNOME 50** (medido: Shell 50.4, Fedora 44, Wayland).

Al final no es una carpeta de notas: es un proyecto instalable.

```bash
./install.sh
```

Eso instala **todo lo necesario** (deps, theme GTK, theme del shell, extensiones, dconf, **zsh + Oh My Posh night-owl** como en esta máquina). En otra major (49 / 51) el script aborta a propósito. Quitar: `./uninstall.sh`.

Hoy el repo es el **plan** más la skill `.cursor/skills/gnome-os-uiux/`. El `.sh` y `src/` se escriben cuando empiece la implementación. Spec: [docs/06-paquete-e-instalador.md](docs/06-paquete-e-instalador.md).

Cómo se construye el overlay (skill, mapa, grafo, loop): [PLAN.md](PLAN.md).

| Archivo | Qué responde |
| --- | --- |
| [PLAN.md](PLAN.md) | ¿Es posible? Arquitectura y fases |
| [docs/01-skill-os-uiux.md](docs/01-skill-os-uiux.md) | Spec de la skill que vamos a crear |
| [docs/02-mapa-superficies.md](docs/02-mapa-superficies.md) | Inventario físico/gráfico de GNOME |
| [docs/03-grafo-dependencias.md](docs/03-grafo-dependencias.md) | Cómo se conecta todo |
| [docs/04-tareas.md](docs/04-tareas.md) | De grafo → cola de trabajo |
| [docs/05-loop-pulido.md](docs/05-loop-pulido.md) | Cómo un agente pule cada tarea en automático |
| [docs/06-paquete-e-instalador.md](docs/06-paquete-e-instalador.md) | Producto: GNOME 50 + install.sh |
| [docs/07-shell-zsh-ohmyposh.md](docs/07-shell-zsh-ohmyposh.md) | zsh + Oh My Posh night-owl, como está aquí |
| [docs/08-objetivo-apple-y-criterio-build.md](docs/08-objetivo-apple-y-criterio-build.md) | Cierre Apple + construir vs reusar |
# gnome_beautiful
