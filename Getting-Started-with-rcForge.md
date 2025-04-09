Welcome to rcForge! This guide will get you up and running quickly.

### Prerequisites

- **Bash Version:** rcForge's core utilities require **Bash version 4.3 or higher**. macOS users often need to install a newer version (the default is usually older).
  - On macOS, install via [Homebrew](https://brew.sh/): `brew install bash`. Ensure the new version is in your PATH ahead of the system version.
- **Standard Unix Utilities:** `curl` or `wget` is needed for the installer.
- **Git:** (optional) Recommended for managing and synchronizing your configurations.
- **Cloud storage:** (optional) Your configuration can also be sychronized using any cloud storage solution that supports all of the platforms you are on. Git is generally recommended because of it's portability.

### Installation

Install or upgrade rcForge using this command in your terminal:

```
curl -fsSL https://raw.githubusercontent.com/mhasse1/rcforge/main/install-script.sh | bash
```

This command downloads and executes the installer script, which places rcForge in `~/.config/rcforge/`.

Alternatively, you can download the installer from [GitHub](https://raw.githubusercontent.com/mhasse1/rcforge/main/install-script.sh) and view the code or run it after downloading.

### First Activation

To activate rcForge in your *current* shell session, run the following command.  I recommend starting a subshell and having a second terminal open before you do this -- it's still early days for this package. 

>  **Emergency Exit**
>
> The system provides an emergency exit immediately as the process starts.
>
> ```
> [INFO] Initializing rcForge v0.4.1. (Press '.' within 1s to abort).
> ```
>
> You can use this if your configuration ever loops or kicks you out of your shell before you can fix it.

To get started with your initial test:

```
zsh # (or bash)
source ~/.config/rcforge/rcforge.sh
```

**Important:** The installer adds a *commented-out* source line to your `~/.bashrc` and `~/.zshrc` files. After testing manually, you **must uncomment** this line in the relevant file(s) for rcForge to load automatically in new shell sessions.

The default config follows a lot of my own preferences, however, the rest of your `rc` remains untouched so that you can migrate into rcForge at your own pace.

(Almost) Everything in the systm is modular, so it's easy to replace or remove the default configuration.

### Verification

Check if rcForge is active by listing its available commands.

```
$ rc list
rcForge Utility Commands (v0.4.1)

Available commands:
  chkseq
    Checks for sequence number conflicts in rcForge configuration scripts

  concat-files
    Finds files and concatenates their content with markers.

  diag
    Creates diagrams of rcForge configuration loading sequence

  export
    Exports rcForge shell configurations for use on remote systems

Use 'rc <command> help' for detailed information about a command.
```

### Your First Customization: The Prompt

Probably the most personalized and religion-inducing thing about any shell environment is the prompt (other than the shell itself).  So let's get to making that prompt your's (though if you want to give mine a try I won't be offended).

**Note** there is a README.md file at `~/config/rcforge/rc-scripts/README.md` that provides an overview of the naming conventions and a suggestion for sequence number ranges.

1. The entire system is contained in `~/.config/rcforge`.  Feel free to poke around and make yourself at home. The `system` folder contains the core of rcFroge and these files all have the potential to be overwritten during an upgrade.  Nothing outside of this folder will be changed by the system other than writing output files `~/.config/rcforge/docs`, but more on this later. Let's give a quick overview of the folder structure.

   ```
   ~/.config/rcforge/
   ├── docs        # checksums, diagrams
   ├── rc-scripts  # your startup scripts
   └── system      # rcForge system files
       ├── core    # core scripts
       ├── lib     # core libraries (sourcable)
       └── utils   # included rc commands
   ```

2. All of the initialization scripts are located in `~/.config/rcforge/rc-scripts`. The naming convention is rigid, so follow it carefully. It follows the `init` pattern, but with a couple tweaks:

   In `350_global_bash_prompt.sh`

   * **350** - is the loading order.  The easy way to think of this is that it must be unique, but as you can see form the examples, there are two `350` scripts, but one runs in `bash` and the other in `zsh`, so they do not share an execution path. If we added `350_global_common_foo.sh` there would be a conflict and the order would be dictated alphabetically.
     * **`rc chkseq`** - run this command to have the system check for sequence problems. `rc chkseq --fix` provides an automated guess of how to fix conflicts, but check it afterwards to make sure it guessed right.
     * **`rc diag`** - will create a drawing in ASCII, GraphViz, or Mermaid (the default) showing the executiion path for the current system and shell.
   * **global** - this is a global, not machine specific implementation. Options are `global` or a hostname, in which case this would execute only on that host.
   * **bash** - it is specific to `bash`. Options are
     * **bash|zsh** - the system should work with any POSIX shell and might work with so-called exotics, but right now all testing is in these two shells.
     * **common** - the script runs in any shell
   * **prompt** - descriptive text of your choosing
   * **.sh** - the _required_ extension
   * **permissoins** - these files must be set executable. By default the system sets `700` for scripts and `600` for other files. This was chosen because it is common to find API keys and other sensitive information embedded in `rc` files.

   Putting all of that together, use your editor of choice and modify the `350`-file for your shell to put your preferred prompt in place. You'll notice there are a lot of helper functions in here to get your prompt just the way you want it, but you can also delete it all and replace it with `export PS1=$ `.

3. If it is not already, make the script executable (rcForge expects scripts to be):

   ```
   chmod 700 ~/.config/rcforge/rc-scripts/350_global_bash_prompt.sh
   ```
   
4. Reload your shell or start a new one to pick up the changes you just made.

   ```
   reload
   # reload is a default alias in rcForge. you can also use
   exec $SHELL -l
   # speaking of which: there are a lot of aliases built into the system
   # check out 400_global_common_aliases.sh to see and edit them.
   ```

You're now set up with rcForge. Explore the other documents to understand more concepts and commands.