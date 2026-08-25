# Shell en el instalador: zsh + Oh My Posh (como en esta máquina)

`install.sh` no solo deja el overlay de GNOME 50. También deja **la misma consola** que usas aquí. Esta ficha es el snapshot de cómo está instalado *ahora* (Fedora 44) y qué tiene que reproducir el script. No se escriben los archivos todavía.

No es Oh My Zsh. Es zsh pelado + Oh My Posh + cuatro plugins de `zsh-users` + fzf + FiraCode Nerd Font.

## Snapshot local (fuente de verdad)

| Pieza | Cómo está aquí |
| --- | --- |
| Login shell | `/usr/bin/zsh` (`chsh`, no un exec en `.bashrc`) |
| zsh | RPM `zsh-5.9-21.fc44` → `/usr/bin/zsh` |
| Oh My Posh | RPM Fedora `oh-my-posh-28.10.0-3.fc44` → `/usr/bin/oh-my-posh` (no brew, no `curl \| bash`) |
| Tema | `night-owl` en `~/.cache/oh-my-posh/themes/night-owl.omp.json` |
| Init | `eval "$(oh-my-posh init zsh --config ~/.cache/oh-my-posh/themes/night-owl.omp.json)"` al tope de `~/.zshrc` |
| Plugins | git clones en `~/.zsh/` (no framework) |
| fzf | RPM `fzf-0.74.2-1.fc44` + `source <(fzf --zsh)` |
| Fuente | FiraCode Nerd Font **v3.4.0** (Fira Code 6.2) en `~/.local/share/fonts/FiraCode/` |
| Terminal | Ptyxis: `FiraCode Nerd Font Mono 12`, `use-system-font=false`, opacity 0.8 |
| Oh My Zsh | **No** está. No instalarlo. |

### Plugins (clones, 2025-04-30)

| Repo | Destino | HEAD medido |
| --- | --- | --- |
| https://github.com/zsh-users/zsh-autosuggestions.git | `~/.zsh/zsh-autosuggestions` | `85919cd` |
| https://github.com/zsh-users/zsh-syntax-highlighting.git | `~/.zsh/zsh-syntax-highlighting` | `1d85c69` |
| https://github.com/zsh-users/zsh-history-substring-search.git | `~/.zsh/zsh-history-substring-search` | `14c8d2e` |
| https://github.com/zsh-users/zsh-completions.git | `~/.zsh/zsh-completions` | `d3578ed` |

El `.zshrc` local hace `fpath=(~/.zsh/zsh-completions/src $fpath)` **antes** de `compinit`, y carga highlighting **después** de autosuggestions (orden que pide upstream).

### `~/.zshrc` — qué es el setup vs qué es de esta máquina

**El instalador reproduce esto:**

- Bloque Oh My Posh (night-owl).
- History: `HISTSIZE`/`SAVEHIST` 50000, `SHARE_HISTORY`, ignore dups/space, `INC_APPEND_HISTORY`.
- Completion: `compinit`, matcher case-insensitive, `menu select`, `LS_COLORS`.
- Los 4 plugins + binds: flechas = history-substring-search, Ctrl+←/→ palabras, Home/End/Delete.
- Options: `AUTO_CD`, `CORRECT`, `NO_BEEP`, `INTERACTIVE_COMMENTS`, `GLOB_DOTS`.
- Aliases genéricos: `ls --color`, `ll`, `la`, `grep`, `df/du/free -h`, `..` / `...`, `cls`.
- `source <(fzf --zsh)`.
- `PATH` incluye `$HOME/.local/bin`.

**No se copia** (es de esta caja, no del producto):

- `~/.zshenv` → `source ~/.cargo/env`
- `NVM_DIR` / nvm
- `AGENT_BROWSER_EXECUTABLE_PATH`
- PATH de Antigravity
- Aliases `nv`, `temps`, `update`, `steam='nice -n 10 steam'`

Esos se quedan fuera del template. Si más adelante quieres un perfil “máquina garoford”, es otro archivo, no el default del `.sh`.

## Qué hace `install.sh` (paso shell)

Va **después** del gate GNOME 50 y del `dnf` de deps del overlay. `sudo` solo para paquetes.

1. **Paquetes Fedora** (mismo canal que aquí, no el installer oficial de Jan):
   - `zsh`
   - `oh-my-posh`
   - `fzf`
2. **Fuente** — copiar `src/dotfiles/fonts/FiraCode/` (Nerd Fonts v3.4.0) a `~/.local/share/fonts/FiraCode/` y `fc-cache -f`. Si falta el árbol en el repo, bajar el zip `FiraCode.zip` de Nerd Fonts **v3.4.0** (no “latest”, para que los glifos coincidan con night-owl). No usar `oh-my-posh font install` como camino principal: aquí las TTF viven en home, no en un path de OMP.
3. **Tema** — escribir `~/.cache/oh-my-posh/themes/night-owl.omp.json` desde `src/dotfiles/oh-my-posh/night-owl.omp.json` (copia del que ya tienes). El RPM de Fedora **no** instala temas en `/usr/share`.
4. **Plugins** — si no existen, `git clone --depth 1` de los 4 repos a `~/.zsh/<nombre>`. Si ya están, no resetear (no pisar cambios locales).
5. **`~/.zshrc`** — si no hay: escribir el template. Si hay y **no** tiene el `eval "$(oh-my-posh init zsh…night-owl…)"`: prepend del bloque OMP + source de plugins **solo si faltan**, sin reescribir el rc entero. Backup a `~/.local/share/gnome-beautiful/backup-<ts>/zshrc`.
6. **Login shell** — si `getent passwd $USER` no es `/usr/bin/zsh`: `chsh -s /usr/bin/zsh`. Guardar el shell anterior en el backup. `chsh` puede pedir contraseña; si falla, el script lo dice y no aborta el overlay de GNOME.
7. **Ptyxis** (si el schema existe):
   - `org.gnome.Ptyxis use-system-font false`
   - `org.gnome.Ptyxis font-name 'FiraCode Nerd Font Mono 12'`
   - No tocar opacity / window-size (gusto de esta sesión, no del producto).
8. **Verificar** — `zsh -c 'oh-my-posh --version'` y que el tema exista. No hace falta abrir Ptyxis.

`./install.sh --no-dnf` igual aplica theme, plugins, zshrc y dconf de Ptyxis; falla si no están `zsh` / `oh-my-posh` / `fzf`.

## `uninstall.sh` (paso shell)

- Restaura `~/.zshrc` desde el backup **solo si** el instalador lo tocó.
- No borra `~/.zsh/` ni las fuentes (el usuario puede quererlos).
- No hace `dnf remove zsh oh-my-posh fzf`.
- No hace `chsh` atrás salvo `--restore-shell` y que el backup tenga el shell previo.
- Revierte la font de Ptyxis solo si el backup tiene el valor anterior.

## Forma prevista en el repo (cuando se implemente)

```
src/dotfiles/
├── zshrc                 # template (sin nvm/cargo/steam)
├── oh-my-posh/
│   └── night-owl.omp.json
└── fonts/
    └── FiraCode/         # Nerd Fonts v3.4.0 (o script que baje ese tag)
```

`manifest/target.json` anota el stack medido:

```json
"shell": {
  "login": "/usr/bin/zsh",
  "zsh": "5.9",
  "oh_my_posh": "28.10.0",
  "oh_my_posh_theme": "night-owl",
  "fzf": "0.74.2",
  "font": "FiraCode Nerd Font Mono 12",
  "nerd_fonts": "3.4.0"
}
```

## Qué no hacer

- No instalar Oh My Zsh ni Starship.
- No usar el script `https://ohmyposh.dev/install.sh` (aquí es el RPM de Fedora).
- No clonar `oh-my-posh` desde git.
- No cambiar el tema a otro “más GNOME”. Night-owl es el look.
- No exigir Nerd Font a nivel sistema (`/usr/share/fonts`); va en `$HOME` como ahora.
