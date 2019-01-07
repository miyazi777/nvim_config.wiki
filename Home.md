Welcome to the nvim_config wiki!

# .zshrc
```
#
# Executes commands at the start of an interactive session.
#
# Authors:
#   Sorin Ionescu <sorin.ionescu@gmail.com>
#

# Source Prezto.
if [[ -s "${ZDOTDIR:-$HOME}/.zprezto/init.zsh" ]]; then
  source "${ZDOTDIR:-$HOME}/.zprezto/init.zsh"
fi

# Customize to your needs...

### basicly setting
### editor
export EDITOR=nvim

### code
export LANG=ja_JP.UTF-8

### color
export TERM=screen-256color
autoload colors
colors

### prompt
# 通常時
#PROMPT="%F{red}%B[%d] > %b%f"

### autocomplete
autoload -Uz compinit && compinit

#zstyle ':completion:*' menu select=2        # ctrl-f,ctrl-bで補完候補を移動
#zstyle ':completion:*:cd:*' ignore-parents parent pwd
#zstyle ':completion:*:descriptions' format '%BCompleting%b %U%d%u'

### incremental auto complete setting


# Ctrl-^ で cd ..
# https://github.com/arael/configs/blob/57650c837500ad916f7f7f18903070db354ec58b/zsh/zshrc.prezto#L140
function cdup() {
  echo
  cd ..
  prompt_${prompt_theme}_precmd
  zle reset-prompt
  return 0
}
zle -N cdup
bindkey '^\^' cdup


### auto-fu.zshの設定
#source $HOME/.zsh/auto-fu.zsh/auto-fu.zsh
#function zle-line-init(){
#    auto-fu-init
#}
#zle -N zle-line-init
## 「-azfu-」を表示させないための記述
#zstyle ':auto-fu:var' postdisplay $''

#source ~/auto-fu.zsh/auto-fu.zsh
#function zle-line-init () {
#     auto-fu-init
#}
#zle -N zle-line-init
# -azfu-を表示しない
#zstyle ':auto-fu:var' postdisplay $''
#zstyle ':completion:*' completer _oldlist _complete

### npm completion
#npm completion

### command history
HISTFILE=~/.zsh_history
HISTSIZE=1000
SAVEHIST=1000

### cdr setting
autoload -Uz is-at-least
if is-at-least 4.3.11
then
  autoload -Uz chpwd_recent_dirs cdr add-zsh-hook
  add-zsh-hook chpwd chpwd_recent_dirs
  zstyle ':chpwd:*' recent-dirs-max 1000
  zstyle ':chpwd:*' recent-dirs-default yes
  zstyle ':completion:*' recent-dirs-insert both
fi

### PATH
# OpenNI2
source /Users/miyajimatakeshi/OpenNI2/OpenNIDevEnvironment
source /Users/miyajimatakeshi/NiTE-2.0.0/NiTEDevEnvironment


### peco
# ls alias
#if [ -x "`which peco`" ]; then
#	alias ll='ls -la | peco'
#fi

# cd history


### incremental search
#source ~/zsh/incr/incr*.zsh

### z setting
_Z_CMD=j
source ~/z/z.sh
precmd() {
  _z --add "$(pwd -P)"
}

### peco + cdr setting
#function peco-cdr() {
#  local selected_dir=$(cdr -l | awk '{ print $2  }' | peco)
#  if [ -n "$selected_dir" ]; then
#    BUFFER="cd ${selected_dir}"
#	zle accept-line
#  fi
#  zle clear-screen
#}
#zle -N peco-cdr
#bindkey '^F' peco-cdr

# git branch select by peco
#function peco-branch () {
#  local branch=$(git branch | peco | tr -d ' ' | tr -d '*')
#  if [ -n "$branch" ]; then
#    if [ -n "$LBUFFER" ]; then
#      local new_left="${LBUFFER%\ } $branch"
#    else
#      local new_left="$branch"
#    fi
#    BUFFER=${new_left}${RBUFFER}
#    CURSOR=${#new_left}
#  fi
#}
#zle -N peco-branch
#bindkey '^xb' peco-branch # C-x b でブランチ選択
#alias -g B='`git branch | peco --prompt "GIT BRANCH>" | head -n 1 | sed -e "s/^\*\s*//g"`'
#alias -g AB='`git branch -a | peco --prompt "GIT BRANCH>" | head -n 1 | sed -e "s/^\*\s*//g"`'

# memo setting
#alias memo='vi ~/memo/memo.md'
#alias gemmemo='vi ~/memo/ruby/gem.md'

# docker setting
alias d='docker'
alias dc='docker-compose'
alias dm='docker-machine'
alias d-clean-img='docker rmi $(docker images --filter "dangling=true" -q --no-trunc)'
alias d-clean-con='docker rm $(docker ps -aq)'
#alias dm='dinghy'
#alias dm-start='dinghy start && eval "\$(dinghy shellinit)"'
#alias dm-env='eval "\$(dinghy shellinit)"'

#alias dm-start='docker-machine start default && eval "$(docker-machine env default)"'
#alias dm-env='eval "$(docker-machine env default)"'

# git setting
alias g='git'
alias ggraph='git log --oneline --graph --decorate'
git config --global alias.co 'checkout'
git config --global alias.codev 'checkout development'
git config --global alias.st 'status'
git config --global alias.cob 'checkout -b'
git config --global alias.cm 'commit -m'

# aws-cli setting
source /usr/local/bin/aws_zsh_completer.sh

# rcmdnk/trash setting
alias rm="trash -i"

# hub setting
function git(){hub "$@"}

# fridaynight memo setting
#alias fmemo='vi ~/fridaynight/memo/fmemo.md'
#alias cmemo='vi ~/fridaynight/memo/codenberg_memo.md'

# yarn setting
export PATH="$PATH:`yarn global bin`"

# python setting
export PYENV_ROOT=${HOME}/.pyenv
if [ -d "${PYENV_ROOT}" ]; then
    export PATH=${PYENV_ROOT}/bin:$PATH
    eval "$(pyenv init -)"
    eval "$(pyenv virtualenv-init -)"
    #export PYENV_VIRTUALENV_DISABLE_PROMPT=1
fi

# rbenv setting
eval "$(rbenv init -)"

# fzf
export FZF_DEFAULT_COMMAND='rg --files --hidden --follow --glob "!.git/*"'
export FZF_DEFAULT_OPTS='--height 50% --exact --reverse --border'
alias fz='fzf'

alias -g B='`git branch | fzf | head -n 1 | sed -e "s/^\*\s*//g"`'

## fzf & cd
# fd - cd to selected directory
fd() {
  local dir
  dir=$(find ${1:-.} -path '*/\.*' -prune \
                  -o -type d -print 2> /dev/null | fzf +m) &&
  cd "$dir"
}

# nvim setting
alias nv='nvim'
alias vi='nvim'
alias vim='nvim'

# direnv setting
eval "$(direnv hook zsh)"

# go lang setting
export GOPATH=$HOME/.golang
export GOROOT=$( go env GOROOT )
export PATH=$GOPATH/bin:$PATH

# zshenv
source ~/.zshenv

# fzf setting2
[ -f ~/.fzf.zsh ] && source ~/.fzf.zsh


# pet setting

## register command
function prev() {
  PREV=$(fc -lrn | head -n 1)
  sh -c "pet new `printf %q "$PREV"`"
}

## select snippets
function pet-select() {
  BUFFER=$(pet search --query "$LBUFFER")
  CURSOR=$#BUFFER
  zle redisplay
}
zle -N pet-select
bindkey '^s' pet-select


```

# .tmux.conf
```
#  設定を再読み込みm
# bind C-r source-file ~/.tmux.conf \; display "~/.tmux.conf is reload!"
#
# prefix setting
unbind C-b
set -g prefix C-j
bind C-j send-prefix

# paneの移動
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R
bind -r H resize-pane -L 5
bind -r J resize-pane -D 5
bind -r K resize-pane -U 5
bind -r L resize-pane -R 5

# Vi キーバインド
set-window-option -g mode-keys vi

# Prefix + v でコピーモード開始
#bind-key v copy-mode \; display "COPY MODE!"
#bind-key -t vi-copy v begin-selection

# Prefix+Enter/y でコピー
#bind-key -t vi-copy Enter copy-pipe "reattach-to-user-namespace pbcopy"
#bind-key -t vi-copy y     copy-pipe "reattach-to-user-namespace pbcopy"

# Prefix+p でペースト
# クリップボードにも保存されているので Cmd-v でもペースト可能
#bind-key p paste-buffer

# vim <=> tmux間でクリップボード利用を可能にする
#set-option -g default-command "reattach-to-user-namespace -l $SHELL"

# vim <=> tmux間でクリップボード利用を可能にする
set-option -g default-command "exec reattach-to-user-namespace -l $SHELL"
# vi キーバインド
setw -g mode-keys vi

# Prefix + v でコピーモード開始
bind-key    -T copy-mode-vi v     send-keys -X begin-selection

# Prefix+Enter/y でコピー
bind-key    -T copy-mode-vi y     send-keys -X copy-pipe-and-cancel "reattach-to-user-namespace pbcopy"
bind-key    -T copy-mode-vi Enter send-keys -X copy-pipe-and-cancel "reattach-to-user-namespace pbcopy"


# tmux-resurrect-auto plugin setting
set -g @tpm_plugins '                \
  tmux-plugins/tpm                   \
  tmux-plugins/tmux-resurrect        \
  tmux-plugins/tmux-resurrect-auto   \
  tmux-plugins/tmux-scroll-copy-mode \
'

# tmux sensible
set -g @plugin 'tmux-plugins/tmux-sensible'
# tmux scroll copy mode
set -g @plugin 'nhdaly/tmux-scroll-copy-mode'

# tmux plugin manager
run-shell '~/.tmux/plugins/tpm/tpm'

# 256色サポート
set -g default-terminal "screen-256color"
set -g terminal-overrides 'screen:colors=256'


# Prefix key
#unbind C-b
#set -g prefix C-t
#bind C-t send-prefix

# ウィンドウ番号1から開始する
#set-option -g base-index 1

# ウィンドウ(タブ)を閉じた時、ウインドウ番号を付番をしなおす
#set-option -g renumber-windows on

# ペインのインデックスを1から開始する
#set-option -g pane-base-index 1


# ペインの移動(ローテート)
#bind -n C-o select-pane -t :.+

# ペインの分割
#bind | split-window -h  # 縦分割
#bind - split-window -v  # 横分割


# マウスの設定
#set -g mouse on
#bind -n WheelUpPane if-shell -F -t = "#{mouse_any_flag}" "send-keys -M" "if -Ft= '#{pane_in_mode}' 'send-keys -M' 'select-pane -t=; copy-mode -e; send-keys -M'"
#bind -n WheelDownPane select-pane -t= \; send-keys -M

set-option -g mouse on
bind -n WheelUpPane if-shell -F -t = "#{mouse_any_flag}" "send-keys -M" "if -Ft= '#{pane_in_mode}' 'send-keys -M' 'select-pane -t=; copy-mode -e; send-keys -M'"
bind -n WheelDownPane select-pane -t= \; send-keys -M
bind -n C-WheelUpPane select-pane -t= \; copy-mode -e \; send-keys -M
#bind -t vi-copy    C-WheelUpPane   halfpage-up
#bind -t vi-copy    C-WheelDownPane halfpage-down
#bind -t emacs-copy C-WheelUpPane   halfpage-up
#bind -t emacs-copy C-WheelDownPane halfpage-down

## 2.0以前の設定
#set-window-option -g mode-mouse on
#set-option -g mouse-select-window on
#set-option -g mouse-select-pane on
#set-option -g mouse-resize-pane on

# 色コード: http://www.calmar.ws/vim/256-xterm-24bit-rgb-color-chart.html
#
# ステータスバーの色
set -g status-fg colour253
set -g status-bg colour237

# ステータスバーの位置
#set-option -g status-position bottom

# ステータスバー左隅に出すもの
#set -g status-left '#[fg=colour64, bold]#S'

# ステータスバー右隅に出すもの
#set -g status-right ''
#

# status line color
#set -g status-fg yellow
#set -g status-bg black

# window-status-current color
setw -g window-status-current-fg black
setw -g window-status-current-bg yellow
setw -g window-status-current-attr bold#,underscore

# pane-active-border color
set -g pane-active-border-fg black
set -g pane-active-border-bg yellow

# prefix keyが押された時にstatus lineの色を反転させる
set-option -g status-left '#[fg=cyan,bg=#303030]#{?client_prefix,#[reverse],} #H[#S] #[default]'

```