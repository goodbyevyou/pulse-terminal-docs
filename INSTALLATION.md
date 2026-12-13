# Instalación / Installation

Source upload pending. After source import, clone and build locally:
```sh
git clone https://github.com/goodbyevyou/pulse-terminal.git
cd pulse-terminal
meson setup build -Dbuildtype=release
ninja -C build -j4
./build/terminal/xfce4-terminal --disable-server
```
Requires Git, C compiler, Meson, Ninja, GTK3, VTE, GLib, Xfce development libraries and other dependencies declared by upstream Meson files. iproute2 supplies ss. Tested prototype environment: Pentoo Linux x86_64.

Optional profiling:
```sh
MULTIUSO_PROFILE=1 ./build/terminal/xfce4-terminal --disable-server
```
Do not replace system Xfce Terminal. --disable-server separates the running instance, not configuration. Clean-clone build still needs verification.
