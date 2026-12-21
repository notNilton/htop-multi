# htop-multi

Multi-host system monitor over SSH in the terminal, featuring an `htop`-inspired `curses` TUI with hybrid support for **Linux** and **macOS**.

Zero external dependencies — built entirely with the Python 3 standard library.

## Features

- **Automatic `~/.ssh/config` discovery**: reads your configured SSH hosts (skipping `User git` entries and deduplicating aliases pointing to the same host by default) plus `localhost`.
- **Parallel, non-blocking collection**: probes all hosts concurrently in a background thread so navigation stays instant and responsive.
- **Hybrid support (Linux + macOS)**: collects OS, architecture, CPU model/cores, CPU %, RAM, `/` disk usage, temperature, load average, uptime, and top processes.
- **Quick actions**: launch remote `htop` (falling back to `top`) or an interactive `ssh` shell directly on the selected host.
- **Persistent ordering**: reorder hosts however you like and the layout is automatically saved to `~/.config/htop-multi/order.json`.
- **CLI mode (`--once`)**: prints a clean summary table to stdout and exits.

## Installation

```bash
git clone git@github.com:notNilton/htop-multi.git
cd htop-multi
mkdir -p ~/.local/bin
ln -sf "$(pwd)/htop-multi" ~/.local/bin/htop-multi
```

Make sure `~/.local/bin` is in your `PATH`.

## Usage

### Interactive TUI mode

```bash
htop-multi
```

Options:
- `-i, --interval <sec>`: refresh interval in seconds (default: `5`)
- `-a, --all`: show all aliases from `~/.ssh/config` without deduplicating by host
- `--once`: print status once to stdout and exit
- `htop-multi host1 host2`: monitor only the specified hosts

### Keybindings

| Key | Action |
| --- | --- |
| `↑` / `↓` or `k` / `j` | Navigate hosts |
| `Enter` or `h` | Open `htop` (or `top`) on the selected host |
| `s` | Open an `ssh` shell on the selected host |
| `K` / `J`, `Shift+↑` / `Shift+↓`, `[` / `]` | Move host up/down (saved automatically) |
| `r` | Refresh now |
| `a` | Toggle unique hosts vs. all aliases |
| `q` | Quit |

## License

MIT
