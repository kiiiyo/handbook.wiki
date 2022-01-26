# Overview

## Install

```
```

## Config file

```
// config.fish

if status is-interactive
  # 
  fish_add_path /usr/local/bin
  fish_add_path /opt/homebrew/bin
end

function fish_user_key_bindings
  bind \cr 'peco_select_history (commandline -b)'
end

# ----------
# aliases
# ----------

alias brew="env PATH=(string replace (pyenv root)/shims '' \"\$PATH\") brew"


# ----------
# pyenv
# ----------

set -Ux PYENV_ROOT $HOME/.pyenv
set -U fish_user_paths $PYENV_ROOT/shims $fish_user_paths

status is-login; and pyenv init --path | source
pyenv init - | source

# ----------
# nodenv
# ----------

set -Ux NODENV_ROOT $HOME/.nodenv
set -U fish_user_paths $NODENV_ROOT/shims $fish_user_paths

status is-login; and nodenv init --path | source
nodenv init - | source

# ----------
# direnv
# ----------

set -g direnv_fish_mode eval_on_arrow    
set -g direnv_fish_mode eval_after_arrow 
set -g direnv_fish_mode disable_arrow



```

## Note

再起動
```
exec fish
```