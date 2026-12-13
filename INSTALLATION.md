# Instalación / Installation

For a fresh local installation, use the existing installer:
```sh
git clone https://github.com/goodbyevyou/pulse-terminal.git
cd pulse-terminal
bash install.sh
~/.local/bin/pulse-terminal
```
Requires Git, C compiler, Meson, Ninja, GTK3, VTE, GLib, Xfce development libraries and other dependencies declared by upstream Meson files. iproute2 supplies ss. Tested prototype environment: Pentoo Linux x86_64.

Optional profiling:
```sh
MULTIUSO_PROFILE=1 ~/.local/bin/pulse-terminal
```
Do not replace system Xfce Terminal. --disable-server separates the running instance, not configuration. Clean-clone build still needs verification.

The installer extracts the archive and builds locally. It refuses an existing installation; use a fresh clone for source updates because previously extracted files may be reused. Back up local changes before reinstalling. The installer itself is unchanged in V11.7.
