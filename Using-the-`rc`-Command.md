The `rc` command is your main gateway to interacting with rcForge utilities and managing your configuration. It acts as a dispatcher, finding and running utility scripts located in `~/.config/rcforge/system/utils/` (system utilities) and `~/.config/rcforge/utils/` (your custom utilities).

### Getting Help

- `rc help` shows the main help page for the `rc` command.

- `rc list` list available commands.

- `rc <command> help` show the help page for that command

### Key Built-in Utilities

rcForge comes with several handy utilities. Here are a few you might use:

- `rc diag`

  Generates diagrams (Mermaid, ASCII, or Graphviz) showing the loading order of your configuration scripts for a specific shell and hostname. Useful for understanding execution flow.

  ```
  # Diagram for current shell/host
  rc diag
  
  # Diagram for bash on host 'server1'
  rc diag --shell=bash --hostname=server1
  
  # Get help for diag options
  rc diag help
  ```
  
- `rc export`

  Creates a single, consolidated configuration file for a specific shell/hostname. Useful for systems where you can't install rcForge directly or need a quick rc file to be more productive.

  ```
  # Export bash config for current host
  rc export --shell=bash
  
  # Export zsh config for host 'laptop' to a specific file
  rc export --shell=zsh --hostname=laptop --output=~/laptop_zsh_config.sh
  
  # Get help for export options
  rc export help
  ```
  
- `rc chkseq`

  Checks for sequence number conflicts in your

Explore other commands using `rc list` and `rc <command> help`.