Welcome to the PHMSP wiki!

How to fix and recover zsh: corrupt history file /home/…/.zsh_history error

cd ~
mv .zsh_history .zsh_history_old
strings .zsh_history_old > .zsh_history
fc -R .zsh_history