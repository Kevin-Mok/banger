# [b]anger

**A file manager inspired by [ranger](https://github.com/ranger/ranger), written in
[Blood](https://github.com/anomalyco/blood).** Ranger's three columns and your own ranger
keys in the terminal, plus the same folders in a window.

The name is **ranger** with its first letter swapped for the **b** of Blood: `[b]anger`. The
command is `banger`.

> **Status: in progress, not usable yet.** The shared parts are built and tested. The two
> programs, `banger` and `banger-gui`, are still being put together, so for now they only
> print a message and stop. Everything below describes version 0.1.0 as planned.

banger is a separate project, not made or endorsed by the ranger team. It shares no code
with ranger: its behavior was taken from the manual and from watching ranger run.

## What it is

- `banger`: a terminal file manager. The screen has a title line, three
  columns (parent folder, current folder, preview), then a status line. It
  uses your terminal's own colors, so your theme still applies.
- `banger-gui`: the same program in a window, with a favorites sidebar,
  folder columns, and a grid of folder pictures.
- Keys, aliases and settings come from your own ranger config at
  `~/.config/ranger/rc.conf`, so the keys you already know keep working.
  Any line banger cannot run is reported, not guessed at.

## Install

You need Blood 0.0.22 on your `PATH`, and Clang 19 or later to build with.
The build uses this repo's own `scripts/cc`; set `BANGER_CLANG` to pick a
different Clang.

From this folder:

```sh
git clone --depth 1 -b v0.0.22 https://github.com/anomalyco/blood.git .ref/blood
scripts/install
```

The first line fetches the Blood packages the build uses. The second builds both release binaries and copies them to `~/.local/bin`, with a
desktop file in `~/.local/share/applications`. It never uses `sudo`. It does
not touch your `r` or `ranger` aliases, your ranger keys, or your i3 config.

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

## What differs from ranger

- `:delete` moves the file to Trash with `gio trash`
  (from glib). It asks first for a folder or for several files. Ranger deletes
  for good. `:delete!` deletes for good here too,
  and always asks first.
- `eval` runs only the known patterns. Every other line is listed by
  `banger --check-config` instead of being run.
- There is a window version. Ranger has none.
- Everything else aims to behave like ranger: the same keys, the same names
  when pasting, the same delete questions, the same sizes.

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
| `bsdtar` | archive listings |
| `xclip` | copying names and paths to the clipboard |

Without a tool, banger shows plain text or a short message instead.

## Known limits

- Images need kitty, and do not work inside tmux.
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
