# El producto: paquete clavado a GNOME 50 + `install.sh`

Este repo no es solo el plan y la skill. **El entregable es un overlay instalable** para *esta* versión de GNOME. El loop de pulido escribe archivos dentro de este paquete; al final (y también en el camino) se instala con un solo script.

## Versión objetivo (medida en esta máquina)

| Pieza | Versión |
| --- | --- |
| Distro | Fedora Linux 44 |
| GNOME Shell | **50.4** (`gnome-shell-50.4-1.fc44`) |
| Mutter | 50.4 |
| GTK 4 | 4.22.4 |
| Libadwaita | 1.9.3 |
| Sesión | Wayland |

El paquete se llama y se versiona contra el **major del shell**: `gnome-beautiful` para **GNOME 50**.

- Instala en `50.x` (50.0–50.99). Un micro (`50.4` → `50.5`) no exige otro repo.
- **No instala** en GNOME 49 ni 51. El script aborta y dice qué hacer (rama/tag de esa major).
- Si en el futuro quieres 51: rama `gnome-51`, se remapea el grafo, no se “adapta” el CSS de 50 a ciegas.

Fuente de verdad de la versión: `manifest/target.json` (el `.sh` y el loop lo leen; no se hardcodea en 8 sitios).

```json
{
  "name": "gnome-beautiful",
  "gnome_major": 50,
  "gnome_shell_measured": "50.4",
  "distro": "fedora",
  "distro_version": "44",
  "session": "wayland",
  "stack": {
    "mutter": "50.4",
    "gtk4": "4.22.4",
    "libadwaita": "1.9.3"
  }
}
```

## Qué se instala (y qué no)

Todo vive en el **usuario**. Cero `dnf` de gnome-shell parcheado, cero reemplazar `/usr/share/gnome-shell`. Así un `dnf upgrade` no te deja el escritorio a medias, y `uninstall.sh` puede volver atrás.

| Capa | Dónde cae |
| --- | --- |
| Tokens GTK / libadwaita | `~/.config/gtk-4.0/gtk.css` (y `gtk-3.0` solo si hace falta) |
| Tokens + chrome del shell | Extensión propia o User Theme → `~/.local/share/themes/gnome-beautiful/` |
| Microfunciones | Extensiones en `~/.local/share/gnome-shell/extensions/` |
| Ajustes (dconf) | Keys documentadas, aplicadas por el script |
| Dependencias de runtime | Las instala el `.sh` (dnf) si faltan |
| Shell (zsh + Oh My Posh) | RPM Fedora + dotfiles en `$HOME`. Snapshot: [07-shell-zsh-ohmyposh.md](07-shell-zsh-ohmyposh.md) |

No entra en v0:

- Sustituir RPMs de `gnome-shell` / `mutter`.
- Parches C que requieran recompilar el escritorio.
- Temas de terceros (WhiteSur, etc.).

Si un nodo del grafo *exige* parche de Mutter, queda `needs-human` y no se mete en el `.sh` hasta que exista un camino user-space.

## Forma del repo (cuando deje de ser solo plan)

```
gnome_beautiful/
├── install.sh              # TODO lo necesario
├── uninstall.sh            # reverse limpio
├── manifest/
│   └── target.json         # GNOME 50, fedora 44
├── src/
│   ├── gtk/                # gtk-4.0 overlay
│   ├── shell-theme/        # gnome-shell.css / scss
│   ├── extensions/         # una carpeta por uuid
│   ├── dconf/              # dumps / keys
│   └── dotfiles/           # zshrc, night-owl, FiraCode Nerd Font (ver doc 07)
├── map/                    # grafo + fichas (trabajo de la IA)
├── evidence/               # before/after
└── docs/                   # este plan
```

El loop **escribe en `src/`**, no en `~`. El `.sh` es el único que copia a home.

## `install.sh`: TODO lo necesario

Un comando, desde la raíz del repo:

```bash
./install.sh
```

Hace, en este orden, y para si algo falla:

1. **Detectar sesión** — `gnome-shell --version`, `XDG_CURRENT_DESKTOP`, wayland/x11.
2. **Gate de versión** — extrae major. Si `!= 50`, exit 1 con mensaje claro.
3. **Dependencias** — `dnf` de lo que falte. Lista mínima prevista:
   - `gnome-shell`, `mutter` (ya están; solo verifica)
   - `libadwaita`, `gtk4`
   - `gnome-tweaks` o `gnome-extensions-app` (activar extensiones)
   - `sassc` si el theme se compila de SCSS
   - `dconf` / `glib2` (gsettings)
   - paquetes de cualquier extensión que no sea self-contained
   - **shell:** `zsh`, `oh-my-posh`, `fzf` (RPMs Fedora, como aquí; no el installer de ohmyposh.dev)
4. **Copiar overlay** — gtk.css, theme, extensiones (uuid + `metadata.json` con `"shell-version": ["50"]`).
5. **Compilar** lo que necesite compile (SCSS → css, schemas de extensión).
6. **dconf** — aplica solo keys listadas en `src/dconf/` (enable user themes, enable nuestras extensiones, nada de un dump ciego del escritorio entero).
7. **Activar extensiones** — `gnome-extensions enable <uuid>` para cada una del manifest.
8. **Shell** — zsh como login, Oh My Posh `night-owl`, plugins `zsh-users`, FiraCode Nerd Font, Ptyxis. Detalle y qué no copiar de esta máquina: [07-shell-zsh-ohmyposh.md](07-shell-zsh-ohmyposh.md).
9. **Verificar** — cada archivo destino existe, cada extensión quedó `ENABLED`, gtk.css está en sitio, `oh-my-posh --version` responde, el tema night-owl está en cache.
10. **Decir cómo recargar** — en Wayland no existe `Alt+F2 r`. El script pide **cerrar sesión** (o avisa si ya recargó lo que se puede: gtk se aplica al abrir apps nuevas). El prompt nuevo aparece en una terminal nueva; no hace falta logout para zsh si ya era el login shell.

Flags:

| Flag | Qué hace |
| --- | --- |
| (ninguno) | instala todo |
| `--dry-run` | imprime el plan, no toca nada |
| `--check` | solo versión + deps, exit 0/1 |
| `--no-dnf` | no instala paquetes; falla si falta algo |

`sudo` solo para el paso dnf. El overlay es 100% `$HOME`.

## `uninstall.sh`

- Quita gtk.css **nuestro** (si el usuario tenía uno previo, se restaura desde backup que hizo `install.sh`).
- Desactiva y borra solo nuestras extensiones / theme.
- Revierte solo las keys dconf que nosotros escribimos.
- No toca otras extensiones ni el tema que ya tenías.
- Shell: restaura `.zshrc` si lo tocó; no `dnf remove` zsh/oh-my-posh; `chsh` atrás solo con `--restore-shell`. Ver doc 07.

Backup en `~/.local/share/gnome-beautiful/backup-<timestamp>/`.

## Ligadura versión ↔ código

- Cada extensión: `"shell-version": ["50"]`. GNOME 51 no la carga.
- `install.sh` lee `manifest/target.json`.
- El mapa/grafo anota `gnome_major: 50`. Un nodo no se “porta” a 51 sin remapear CSS/JS (los selectores del shell cambian entre majors).
- CI mental del loop: si el agente genera CSS contra un selector que no existe en 50.4, la ficha falla.

## Relación con el loop

```
agente pule nodo → escribe src/ → (opcional) ./install.sh --no-dnf
                 → evidencia en la sesión → crítica → siguiente iter
```

Cuando una franja está `polished`, `./install.sh` en otra máquina **GNOME 50** reproduce el mismo overlay. Esa es la prueba de que es un proyecto, no una carpeta de notas.

## Criterio “el proyecto se puede instalar”

- En esta Fedora 44 / GNOME 50.4: `./install.sh` deja el overlay activo sin pasos manuales extra (salvo logout).
- En GNOME 49 o 51: aborta, no deja el escritorio a medias.
- `./uninstall.sh` vuelve al estado anterior.
- No hace falta clonar 8 repos ni leer un wiki de 12 pasos.
