# Roadmap y limitaciones

- Independent executable and configuration; local launcher and desktop branding already exist.
- Resolve the remaining sidebar background color mismatch without changing its fixed layout.
- Clickable server URLs and reliable HTTP identification.
- Reduce CPU overhead and synchronous ss calls.
- Shared monitoring across windows.
- Sidebar preferences and automatic narrow-window hiding.
- Validate cross-user visibility without elevated privileges.
- Long-duration tests, other distributions and packaging.

Current alpha limitations: heuristic classification, incomplete socket ownership, shared upstream preferences and unverified clean-clone build. No release binary yet. X11 detection is implemented; Wayland detection and I/O-bound activity classification remain pending.
