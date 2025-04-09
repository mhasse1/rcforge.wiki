The example given in the Getting Started guide provides much of the same information as this section, but we are more general in our discussion here.

rcForge helps organize your shell environment by replacing large, single configuration files (like `.bashrc`) with smaller, modular scripts.

### Modular Scripts

- All your shell configuration snippets live in `~/.config/rcforge/rc-scripts/`.
- rcForge loads these scripts in a specific, predictable order during shell startup.

### Script Naming Convention

Each script in the `rc-scripts` directory must follow this naming pattern:

```
###_[hostname|global]_[environment]_[description].sh
```

- **`###` (Sequence Number):** A three-digit number (000-999) that determines the loading order. Lower numbers load first.
- `[hostname|global]` (Scope):
  - `global`: The script loads on all machines where rcForge is installed.
  - `<your_hostname>`: The script *only* loads on the machine with that specific hostname (e.g., `laptop`, `server1`). You can find your hostname by running `hostname -s`.
- `[environment]` (Shell):
  - `common`: The script loads for *both* Bash and Zsh shells. Use for shell-agnostic settings like environment variables or simple aliases.
  - `bash`: The script loads *only* when using Bash.
  - `zsh`: The script loads *only* when using Zsh.
- **`[description]` (Description):** A brief, hyphen-or-underscore-separated description of what the script does (e.g., `path_setup`, `git_aliases`, `python_env`).
- **`.sh` (Extension):** All scripts must end with `.sh`.

**Example:** `050_global_common_path.sh` - Loads early (050), on all machines (global), for both shells (common), and likely configures the PATH.

### Loading Order

Scripts are sorted numerically by sequence number (`###`).

### Sequence Number Ranges (Suggestions)

Use these ranges as a guideline for organizing your scripts:

| **Range** | **Purpose**                                           |
| --------- | ----------------------------------------------------- |
| `000-199` | Critical setup (PATH, essential environment vars)     |
| `200-399` | General configuration (editor, history, shell opts)   |
| `400-599` | Aliases and functions                                 |
| `600-799` | Application/Tool specific settings (pyenv, nvm, etc.) |
| `800-949` | Informational displays, cleanup (fortune, motd)       |
| `950-999` | Critical final steps (rarely needed)                  |

By breaking your configuration into these named and sequenced files, you create a more organized and maintainable shell environment.