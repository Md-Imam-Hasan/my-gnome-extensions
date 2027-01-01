# GNOME Shell extensions

Personal collection of **GNOME Shell 45+** extensions written as **ES modules** (`import` / `export`). Each extension lives in its own folder and is installed by copying that folder into your local extensions path under its UUID (GNOME requires the installed folder name to match the `uuid` in `metadata.json`).

## Requirements

- GNOME Shell **45** or later (see each extension’s `metadata.json` for `shell-version`).
- Extensions enabled (e.g. **Extensions** app, or `gnome-extensions`).

## Extensions

| Folder | UUID | Name | Summary |
|--------|------|------|---------|
| [`gnome-system-monitor-extension/`](gnome-system-monitor-extension/README.md) | `system-monitor@muhammad-imam-hasan.com` | System Monitor | Top-bar uptime, CPU, and RAM; dropdown with memory, disk, and network metrics. |
| [`gnome-clipboard-manager-extension/`](gnome-clipboard-manager-extension/README.md) | `clipboard-manager@muhammad-imam-hasan.com` | Clipboard History | Searchable history, categories, optional encrypted JSON persistence; event-driven clipboard capture. |

## Install (any extension)

1. Copy the extension folder to:

   `~/.local/share/gnome-shell/extensions/<uuid>/`

   Example:

   ```bash
   mkdir -p ~/.local/share/gnome-shell/extensions
   cp -r gnome-system-monitor-extension ~/.local/share/gnome-shell/extensions/system-monitor@muhammad-imam-hasan.com
   cp -r gnome-clipboard-manager-extension ~/.local/share/gnome-shell/extensions/clipboard-manager@muhammad-imam-hasan.com
   ```

2. Enable it:

   ```bash
   gnome-extensions enable system-monitor@muhammad-imam-hasan.com
   gnome-extensions enable clipboard-manager@muhammad-imam-hasan.com
   ```

   Or use the **Extensions** application.

3. **Reload GNOME Shell** so changes load:

   - **X11:** Alt+F2, type `r`, Enter.
   - **Wayland:** log out and back in (or restart the session).

## Debug logs

Shell extensions run inside `gnome-shell`. To follow messages (including `log()` output):

```bash
journalctl -f /usr/bin/gnome-shell
```

Filter by UUID, for example:

```bash
journalctl -f /usr/bin/gnome-shell | grep --line-buffered 'muhammad-imam-hasan.com'
```

## Repository layout

```
my-gnome-extensions/
├── README.md                            # This file
├── gnome-system-monitor-extension/      # System Monitor (system-monitor@muhammad-imam-hasan.com)
└── gnome-clipboard-manager-extension/   # Clipboard History (clipboard-manager@muhammad-imam-hasan.com)
```

Each extension folder has its own `README.md` and subfolders include short `README.md` files describing their role.

## License

Add a root `LICENSE` if you distribute these extensions; otherwise treat as private / all rights reserved unless you state otherwise.
