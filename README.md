# ocpro

Convenience wrapper around `opencode` that launches it with a named profile,
using the [OPENCODE_CONFIG_DIR](https://opencode.ai/docs/config/#custom-directory)
feature.

Profiles are just standard OpenCode config directories, stored in `~/.config/ocpro/`.

> [!TIP]
> Keep your global config minimal -- profiles can only add and override, NOT delete.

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

## Installation

Put the `ocpro` script somewhere on your `PATH`:

```sh
cp ocpro ~/.local/bin/ocpro
chmod +x ~/.local/bin/ocpro
```

Optionally, add tab completion for your shell:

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

