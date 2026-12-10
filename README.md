# Chroma Terminal

Colour each terminal window's border on [Hyprland](https://hypr.land) by the
project or the coding agent running in it, so you can tell your agent
sessions apart at a glance.

- **Project colours** (the default): a terminal running a coding agent
  (Claude Code, Codex, Pi, Gemini, opencode…) takes its project's colour.
  Every agent working on the same project shares one colour.
- **Agent colours**: one key switches every border to show *which agent*
  runs there instead: all Claude windows peach, all Codex windows mint, and
  so on.
- **Plain terminals** keep your theme's normal border.

![Project colours: both agents in weather-app share one colour, pixel-game and api-gateway each have their own, the plain shell keeps the theme border](docs/project-colours.png)

*Project colours.* Claude and Codex both work in `weather-app`, so they
share a colour. The plain shell, bottom right, keeps the theme border.

![Agent colours: both Claude windows peach, Codex mint, Pi lavender](docs/agent-colours.png)

*Agent colours,* one key press later: both Claude windows are peach, Codex
mint, Pi lavender.

Colours change by themselves when you `cd` somewhere, start an agent or quit
one, and follow theme changes.

## How it decides

- **Agent:** a process in the terminal whose name is listed under `[agents]`
  in the config.
- **Project:** the git repository the agent works in, or the shell's folder
  when no agent runs. Git worktrees count as their main repository. Outside a
  repository, the folder's name is used.
- **Project colour:** picked from the palette by the project's name, so a
  project usually keeps its colour. Projects open at the same time are kept
  at least one palette step apart, so no two look alike. An agent working
  outside any project is coloured like a project of its own.

## Requirements

- Hyprland with the Lua config (`hyprctl eval` must work); tested on 0.57
- Python 3.11 or newer, standard library only
- `notify-send` (optional) for the mode and config-error notifications

## Install

**Arch Linux (AUR):**

```sh
yay -S chroma-terminal      # or paru, or any AUR helper
```

**Anywhere else:** it's one Python file.

```sh
git clone https://github.com/PushMotta/Chroma_Terminal.git
install -Dm755 Chroma_Terminal/chroma-terminal ~/.local/bin/chroma-terminal
chroma-terminal --once    # colour the open terminals once and print the choices
```

### Start it with the desktop, and bind the toggle key

**Omarchy:** add to `~/.config/hypr/autostart.lua`:

```lua
o.launch_on_start("chroma-terminal")
```

and to `~/.config/hypr/bindings.lua`:

```lua
o.bind("SUPER + ALT + B", "Terminal border colours", "chroma-terminal --toggle")
```

**Other Hyprland setups (Lua config):**

```lua
hl.on("hyprland.start", function() hl.exec_cmd("chroma-terminal") end)
hl.bind("SUPER + ALT + B", hl.dsp.exec_cmd("chroma-terminal --toggle"))
```

If `~/.local/bin` isn't on Hyprland's `PATH`, use the full path.

## Configure

```sh
chroma-terminal --init-config
```

This writes `~/.config/chroma-terminal/config.toml` with the defaults and
comments. Saved changes apply within a second. If the file has a mistake,
the old colours stay and a notification says what's wrong.

| Setting | What it does |
|---|---|
| `palette` | The colours projects are picked from. Keep neighbours clearly different and go round the colour wheel. |
| `[projects]` | Fixed colours for some projects, by repository folder name: `my-app = "#9fc8f0"`. |
| `[agents]` | Which process names count as agents, and each one's colour in agent mode. Add a line to support a new agent. |
| `terminals` | Window classes that count as terminals. Defaults: foot, kitty, Alacritty, Ghostty. |
| `inactive_dim` | How much darker unfocused windows are (`1.0` = same colour). |
| `plain_terminals` | `true` colours terminals with no agent by project too. |

The current mode is kept in `~/.local/state/chroma-terminal/mode`, so it
survives restarts.

## Limitations

- Terminals that run every window from one process (`footclient` with a foot
  server, kitty's single-instance mode) can't be told apart, so their windows
  are left alone. Plain `foot`, Alacritty and Ghostty open a process per
  window.
- An agent is recognised only by its process name (or the first few
  arguments, for agents run as `node …/agent`).

## How it works

It listens to Hyprland's event socket for windows opening and changing
titles, and rescans every few seconds. For each terminal it walks the
process tree under the window's process to find the agent and its working
folder. Each colour becomes a window rule (created with `hyprctl eval`)
matched by a `chroma-<rrggbb>` tag, and windows get or lose that tag.
Rules are used instead of `setprop` because a `setprop` colour can't be
removed again, which would stop a window from going back to the theme
border.

## License

Apache License 2.0. See [LICENSE](LICENSE).
