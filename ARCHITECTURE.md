# Arquitectura / Architecture

PULSE extends the native C/GTK3/VTE terminal rather than embedding a separate Python interface. The experimental changes reside in terminal/terminal-window.c and terminal/terminal-screen.c. The original terminal notebook is placed in a horizontal GtkBox container (fixed, non-draggable sidebar with a 240 px size request) alongside a scrollable sidebar.

## Motor de monitorización
- Linux procfs: /proc/stat, /proc/meminfo, /proc/PID/stat and cmdline.
- Process identity uses PID and start time; CPU tick differences approximate activity.
- Two consecutive active samples and a five-second hold reduce flicker; this heuristic may miss I/O-bound tasks.
- TCP listeners: ss -H -ltnp, cached for five seconds. Socket owner visibility depends on permissions.
- Refresh: one second; static activity update: 1000 ms (no visual animation). Hidden panel skips process refresh. Labels update only when text changes.
- Optional MULTIUSO_PROFILE measures callback elapsed time, not total CPU usage.
- Cairo background follows terminal transparency preferences for the sidebar and layout. A minor background mismatch remains. X11 normal windows are enumerated using EWMH and class hints; process activity is CPU-based and paused states are shown separately.

Language and application classification are heuristic, not exhaustive. The prototype retains upstream application identity and configuration.
