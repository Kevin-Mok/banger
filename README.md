# [b]anger

![banger in kitty: the parent folder, three pictures, and a preview of the selected one](assets/image-preview.png)

**A [ranger](https://github.com/ranger/ranger) rewrite in
[Blood](https://github.com/anomalyco/blood).**

banger is for people who already move through folders with ranger's keys and want a native
program that reads the same `rc.conf`. It keeps the three columns and your own binds in the
terminal, and adds a window with folder columns and a photo grid for the work a terminal
does badly.

As a codebase, it shows how one tested core can drive two very different interfaces. Every
command returns a list of effects instead of touching the disk, so the risky parts of a file
manager (deleting, renaming, permissions, strange file names) are tested without risking a
real file. The core and both interfaces have over 780 tests.

> **Status: work in progress.** Both programs run: moving, opening, copying, renaming,
> deleting, tabs, marks, bookmarks, searching, tagging, bulk rename, the help pager, and code
> and image previews. `banger-gui` adds the list and photo grid. Keys are still being
> audited against ranger's live key table.

![The banger window: a grid with file icons and a folder tile made of its own photos](assets/window-grid.png)

The name is **ranger** with its first letter swapped for the **b** of Blood: `[b]anger`. The
command is `banger`. This is a separate project, not made or endorsed by the ranger team. It
shares no code with ranger: its behavior was taken from the manual and from watching ranger
run.

[Tech stack](#tech-stack-and-why-chosen) · [Benchmarks](#benchmarks) ·
[How it fits together](#how-it-fits-together) · [Install](#install) · [First run](#first-run) ·
[Options](#options) · [Differences from ranger](#what-differs-from-ranger) ·
[Limits](#known-limits) · [Checks](#checks)

## Tech Stack And Why Chosen

| Layer | Choice | Why |
|---|---|---|
| Language | Blood 0.0.22 | Compiles to a native program. Functions declare whether they touch files or start programs, so the compiler shows which code can change your disk. |
| Terminal | Blood's own `tui` package | Draws the screen without another runtime, and can be tested without a terminal. |
| Images in the terminal | kitty's graphics protocol | Shows real pictures. kitty reads PNG files by path, so banger does not decode them. |
| Window | Blood's own `ui` package | Same language and same core as the terminal version. |
| Settings | Your ranger `rc.conf` | No second config to learn or keep in step. |
| Previews | Small outside tools, all optional | `ffmpeg`, `pdftoppm` and others already do this well. A missing tool costs one kind of preview, not the program. |
| Scripts | Bash | Building, checking and installing need nothing else. |

## Benchmarks

Measured with `scripts/bench --json` on 2026-12-24. The app ran in a private tmux pane
(160×45) on 12 cores at load average 7.3, with fixtures from `scripts/make-fixtures
--large`. Each row is 10 launches; the key row is 20 presses. PASS is judged on the median,
except the key row, which uses its 95th percentile. The figures include the harness cost:
3.4 ms per capture-pane poll, 1.6 ms pane relay, 0.08 ms control send.

| Measure | Target | Median | Worst | Result |
|---|---|---|---|---|
| `banger` start to first frame, 155-PNG folder | 50 ms | 17.3 ms | 18.8 ms | PASS |
| `/usr/bin` (3,558 entries) listed and sorted by date | 50 ms | 33.9 ms | 60.0 ms | PASS |
| Generated 100,000-file folder, first screen | 300 ms | 415.1 ms | 718.3 ms | **Missed** |
| Key press to frame written (95th percentile) | 8 ms | 4.59 ms | 4.65 ms | PASS |
| Code preview, 120 lines | 30 ms | 24.9 ms | 27.8 ms | PASS |

Two targets cannot be observed from outside the process, so the bench reports them as SKIP
rather than PASS: image swap needs kitty graphics bytes, and the window's first frame needs
instrumentation inside `banger-gui`. The 100,000-file first screen is the one known miss;
the plan tracks it.

Other processes were using most of the machine during this run, so the numbers are
conservative. Reproduce with:

```sh
scripts/bench --json
```

## How it fits together

![banger showing highlighted Python beside the file list](assets/code-preview.png)

| Folder | What it holds |
|---|---|
| [`core/`](core) | Everything both programs share: config, keys, commands, listings, file changes, previews. No drawing code. |
| [`app/tui/`](app/tui) | `banger`: a title line, parent and current columns, a preview, and a status line, in your terminal's own colors. On screens under 100 columns the two columns take the top half and the preview spans the bottom half. |
| [`app/gui/`](app/gui) | `banger-gui`: favorites sidebar, folder columns, list and photo grid. |
| [`scripts/`](scripts) | Build, checks, test folders and the installer. |

Config lines that banger cannot run are reported, not guessed at. The behavior it aims for is
written down in [docs/ranger-behavior.md](docs/ranger-behavior.md), and the build plan is in
[plans/banger.md](plans/banger.md).

## Install

You need Blood 0.0.22 on your `PATH`, and Clang 19 or later to build with.
The build uses this repo's own `scripts/cc`; set `BANGER_CLANG` to pick a
different Clang.

```sh
git clone https://github.com/Kevin-Mok/banger.git
cd banger
git clone --depth 1 -b v0.0.22 https://github.com/anomalyco/blood.git .ref/blood
scripts/install
```

The second clone fetches the Blood packages the build uses. `scripts/install` builds both
programs and copies them to `~/.local/bin`, with a desktop file in
`~/.local/share/applications`. It never uses `sudo`. It does not touch
your shell aliases, your ranger config, or your window manager config.

- `--prefix DIR` installs somewhere else, for example `--prefix /tmp/try`.
- `--dry-run` prints what it would do, without building or writing.
- `--uninstall` removes the files it installed and nothing else. It reads the
  list of files it wrote in that prefix, so it knows what is its own.

If `~/.local/bin` is not on your `PATH`, add it. To undo:

```sh
scripts/install --uninstall
```

## First run

```sh
banger              # the folder you are in
banger PATH         # some other folder
banger --gui        # the window
banger-gui PATH     # the window, from the desktop file or a shell
```

`banger --check-config` prints how many key binds loaded and lists any config
line it cannot run. It does not open anything.

On a phone, run banger on the PC and connect from Termux over SSH. See
[docs/termux.md](docs/termux.md) for the setup and the known limits.

## Options

```
usage: banger [OPTIONS] [PATH]

  PATH                 folder to open, or a file to select (default: .)
  --selectfile=FILE    open with FILE selected; FILE is never written
  --choosefile=FILE    opening a file quits and writes its path to FILE
  --choosedir=FILE     write the last folder to FILE on quit
  --cmd=COMMAND        run a ranger command at start (repeatable)
  --gui                open the window instead of the terminal
  --check-config       report binds and list lines that cannot run
  --list               print the folder listing
  --json               machine-readable output (needs --list or --check-config)
  --help               show this help and stop
  --version            show the version and stop
  --                   end options, so PATH may start with a dash
```

Environment: `BANGER_ICONS=nerd` switches from the default Unicode symbols to Nerd Font
private-use glyphs.

## What differs from ranger

- `:delete` moves the file to Trash with `gio trash`
  (from glib). It asks first for a folder or for several files. Ranger deletes
  for good. `:delete!` deletes for good here too,
  and always asks first.
- `eval` runs only the known patterns. Every other line is listed by
  `banger --check-config` instead of being run.
- `search_next order=size` and the other `order=` forms are not supported yet.
- There is a window version. Ranger has none.
- Everything else aims to behave like ranger: the same keys, the same names
  when pasting, the same sizes.

The details are in [docs/ranger-behavior.md](docs/ranger-behavior.md).

## Optional tools

None of these are required. Each one adds one kind of preview or one action:

| Tool | What it adds |
|---|---|
| `bat` | colored code for the languages the built-in highlighter does not cover |
| `bmd` | Markdown previews |
| `bjq` | colored JSON previews |
| `ffmpeg` | video previews, from one frame |
| `pdftoppm` | PDF previews, first page |
| `heif-convert` | HEIC photo previews |
| `bsdtar` | archive listings, packing and unpacking |
| `xclip` or `xsel` | copying names and paths to the clipboard |

Without a tool, banger shows plain text or a short message instead.

## Known limits

- Images need kitty, and do not work inside tmux.
- Icons default to standard Unicode symbols, so they show in Termux. Set `BANGER_ICONS=nerd` for Nerd Font icons; that needs the font Hack Nerd Font Mono.
- In the window, the grid does not turn sideways phone photos upright yet.
- No right-click menus in this version.
- The window is tested on X11.
- Trash on another drive stays on that drive until that Trash is emptied.
- Blood 0.0.22 is itself pre-alpha, so small gaps can still surprise you.

## Checks

For the install script (works on any machine):

```sh
bash -n scripts/install
shellcheck scripts/install                    # if it is installed
desktop-file-validate packaging/banger.desktop # if it is installed

p=$(mktemp -d)
scripts/install --prefix "$p"
find "$p" -type f
scripts/install --prefix "$p"        # a second install must also pass
scripts/install --prefix "$p" --uninstall
find "$p" -type f                    # must print nothing
```

For the code (needs Blood and Clang):

```sh
scripts/vendor
blood check core app/tui app/gui
blood lint FILE
scripts/check FILE MIN     # check, lint and tests one file; prints PASS FILE N tests
```

`FILE` is a source file and `MIN` the least number of tests it must run, for
example `scripts/check core/listing.blood 14`.

## License

MIT. See [LICENSE](LICENSE).
