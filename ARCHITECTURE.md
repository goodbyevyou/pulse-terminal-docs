# Arquitectura / Architecture

PULSE extends the native C/GTK3/VTE terminal rather than embedding a separate Python interface. The experimental changes reside in terminal/terminal-window.c and terminal/terminal-screen.c. The original terminal notebook is placed in a horizontal paned container alongside a scrollable sidebar.

## Motor de monitorización
- Linux procfs: /proc/stat, /proc/meminfo, /proc/PID/stat and cmdline.
- Process identity uses PID and start time; CPU tick differences approximate activity.
- Two consecutive active samples and a five-second hold reduce flicker; this heuristic may miss I/O-bound tasks.
- TCP listeners: ss -H -ltnp, cached for five seconds. Socket owner visibility depends on permissions.
- Refresh: one second; animation: 150 ms. Hidden panel skips process refresh. Labels update only when text changes.
- Optional MULTIUSO_PROFILE measures callback elapsed time, not total CPU usage.
- Cairo background follows terminal transparency preferences.

Language and application classification are heuristic, not exhaustive. The prototype retains upstream application identity and configuration.
