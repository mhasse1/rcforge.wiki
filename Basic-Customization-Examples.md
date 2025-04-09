Here are a couple of common customization scenarios using rcForge's modular scripts. Remember to make scripts executable (`chmod 700 <script_path>`).

### Example 1: Setting Environment Variables

Environment variables like `EDITOR`, `PAGER`, or custom ones are typically set early. Use a `common` script if the variable applies to both Bash and Zsh.

**File:** `~/.config/rcforge/rc-scripts/200_global_common_env_vars.sh`

```
#!/usr/bin/env bash
# Set common environment variables

# Set default editor (will be overridden by shell-specific if needed later)
export EDITOR="vim"

# Set default pager with useful options for color and behavior
export LESS="-R -F -X"
export PAGER="${PAGER:-less}"

# Set language settings
export LANG="${LANG:-en_US.UTF-8}"
export LC_ALL="${LC_ALL:-en_US.UTF-8}"

# Example custom variable
export MY_PROJECT_DIR="$HOME/Projects"

# EOF
```

**Explanation:**

- `200`: Sequence number places it in the general configuration range.
- `global`: Applies to all hosts.
- `common`: Applies to Bash and Zsh.
- `env_vars`: Description.
- Uses `export` to make variables available to subprocesses.

### Example 2: Adding Common Aliases and Functions

Aliases and simple functions that work in both Bash and Zsh belong in a `common` script, typically in the 400-599 range.

**File:** `~/.config/rcforge/rc-scripts/400_global_common_aliases.sh`

```
#!/usr/bin/env bash
# Common aliases and functions

# Navigation
alias ..='cd ..'
alias ...='cd ../..'
alias home='cd ~'

# Listing (using colors based on OS detection from utility-functions)
# Note: This relies on IsBSD being available (sourced typically via 050_..._path.sh or similar)
if IsBSD; then
  # macOS ls colors
  export CLICOLOR=1
  alias ls='ls -GF'
  alias ll='ls -lhGF'
  alias la='ls -lahGF'
else
  # GNU ls colors
  alias ls='ls --color=auto -F --group-directories-first'
  alias ll='ls -lhF --color=auto --group-directories-first'
  alias la='ls -lahF --color=auto --group-directories-first'
fi
alias l.="ls -A | grep -E '^\.'"

# Simple function example
# Shows current directory and then lists files
show_files() {
  pwd
  ll # Use the 'll' alias defined above
}

# Git shortcuts (ensure git exists using CommandExists if needed)
if command -v git >/dev/null 2>&1; then
  alias gs='git status'
  alias ga='git add'
  alias gc='git commit'
  # ... add more git aliases
fi

# EOF
```

**Explanation:**

- `400`: Sequence number places it in the alias/function range.
- `global`: Applies to all hosts.
- `common`: Applies to Bash and Zsh (aliases and the simple function work in both).
- `aliases`: Description.
- Includes OS-dependent `ls` aliases for color support.
- Defines a simple shell function `show_files`.
- Conditionally defines `git` aliases only if `git` is installed.

Remember to create shell-specific files (e.g., `_bash_` or `_zsh_`) for configurations that are not compatible with both shells (like `setopt` for Zsh or `shopt` for Bash).
