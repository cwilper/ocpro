# ocpro

OpenCode Profile Switcher. Run [OpenCode](https://opencode.ai) with isolated configuration profiles.

## What it does

`ocpro` lets you maintain separate OpenCode configurations — different API keys, models, settings — under named profiles, and switch between them by name.

Profiles are directories under `${XDG_CONFIG_HOME:-$HOME/.config}/ocpro/`:

```
~/.config/ocpro/
  work/
  personal/
```

Running `ocpro work` launches `opencode` with `OPENCODE_CONFIG_DIR` pointed at `~/.config/ocpro/work/`. Any additional arguments are passed through to `opencode`.

```
ocpro <profile> [opencode-args...]
```

## Installation

Copy or symlink the `ocpro` script somewhere on your `PATH`:

```sh
cp ocpro ~/.local/bin/ocpro
chmod +x ~/.local/bin/ocpro
```

Then add shell integration to get the `ocpro` function and tab completion.

### zsh

Add to your `~/.zshrc`:

```zsh
eval "$(ocpro init zsh)"
```

### bash

Add to your `~/.bashrc`:

```bash
eval "$(ocpro init bash)"
```

### fish

Add to your `~/.config/fish/config.fish`:

```fish
ocpro init fish | source
```

## Usage

```sh
# Create a profile
mkdir -p ~/.config/ocpro/work

# Launch opencode with that profile
ocpro work

# Pass arguments through to opencode
ocpro work --help

# Tab-complete profile names
ocpro <TAB>
```
