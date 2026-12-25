# banger: ranger in Blood, with fast images and an optional window

Workers: read `prompts/banger-card.md` first. Your card ID is in your launch message.

## Context

Ranger does the job but starts slowly (`ranger --version` alone took 485-546 ms here, 3 runs) and shows images late.
The goal is a native replacement, written in Blood:

- **`banger`**: a terminal file manager with ranger's three columns. It reads the live ranger config, so every keybind stays the same. Large folders and image previews appear at once.
- **`banger-gui`** (also `banger --gui`): the same program in a window. Favorites sidebar, then folders left to right, with the same keys and Fondly's look.
- **`blood-tui` skill**: a reusable base for later Blood CLI and TUI apps.

**Decided by Kevin:** Blood's own `tui` package (not OpenTUI). Blood's own `ui` package (not Rune). TUI, GUI and skill in one swarm. MIT license. Syntax highlighting for code previews, with `bjq` for JSON. As many parallel eco workers as allowed, with Claude orchestrating.

**Where this plan lives:** plan mode allows only this file. Step 1 after approval copies it to `/home/kevin/coding/ranger-blood/plans/banger.md` and commits it. That folder is empty and not yet a Git repository.

## Facts checked on this machine (2026-12-24)

| Claim | Result | Effect on the plan |
|---|---|---|
| Blood is usable | 0.0.22, released today, pre-alpha. A copy runs from `/tmp/opencode/blood-opt`, but nothing is installed | Pin `0.0.22`. Install properly in bootstrap |
| A C compiler is ready | No Clang on `PATH`. The only one is in `/tmp` and can vanish | **Ask user:** `sudo apt install clang-19 lld-19` |
| Blood `tui` can show images | No image output. `terminal.Host.write` sends raw bytes | Card `kitty-images` writes the Kitty protocol |
| Blood `ui` builds here | All desktop headers are present. `wgpu-native` v29 is missing | Bootstrap downloads it (16 MB). `ui` needs Clang 19 or later |
| Copy BloodDisk's setup | It has **no license** | Do not copy it. Follow the wrapper in Blood's `pkg/ui/README.md` |
| Port ranger's code | GPL-3.0, as is `ranger_devicons` | MIT means nobody opens their source. Use `man ranger` and black-box runs |
| `bbat` highlights everything | 24 languages, under 10 ms. Lua, Kotlin, Swift, PHP, Ruby, TeX, Nix and Solidity are not among them | Fall back to `bat`, which lists all eight |
| `bjq` colors JSON | Yes with `-C`, though its help says it never does | Use `bjq -C .` |
| Keybinds | 1,093 generated in `key_mappings.conf`, plus `rc.conf`. 12 `map` lines, the chmod loops, and most console and task-list keys are Python `eval` | Parse the live files. Translate the fixed `eval` patterns |
| Blood `Stat` | Has no access time | Sort by atime calls GNU `stat` |
| Blood `std.hash` | Has no MD5, which the shared thumbnail cache needs | Card `thumb-store` adds it |
| Right-click in Blood `ui` on X11 | 0.0.22 forwards only the left button and the wheel | No context menus in version 1 |
| Eco worker quota | 78% of the week left, 0 eco workers running, 12 cores | Cap of 10 is available |

## Prior art

| Project | License | Borrow | Avoid |
|---|---|---|---|
| Fondly (`/home/kevin/coding/fondly`) | MIT, Kevin's | `src/ui/theme.rs` palette, `src/mosaic.rs` folder tiles, `src/thumbs.rs` cache rule, `src/ui/naming.rs` | Its Rune calls |
| `anomalyco/blood` `apps/bdu`, `apps/bterm` | MIT | Real TUI loops, keymaps and tests | Unpinned `dev` |
| `sxyazi/yazi` | MIT | Idea: cancel stale previews, preload neighbours | Plugin system |
| `gokcehan/lf` | MIT | Idea: small command set | - |
| `ranger/ranger`, `ranger_devicons` | GPL-3.0 | Behavior only | Reading or copying source |

No Blood file manager turned up in a GitHub search.

## Design

**Terminal:** title line, then columns 1:3:4 (parent, current, preview), then a status line. It uses the terminal's own palette colors, so pywal still applies, and paints no background except the selection, so the wallpaper shows through. Sizes print as in the screenshot (`558 K`, `1.81 M`, `131 B`). Pressing a prefix key lists what can follow.

**Window:** Fondly's palette (`#0e0f11` background, `#16181b` surface, `#4c8dff` accent).
- Sidebar: Favorites (the GTK bookmarks, then ranger bookmarks), then Devices with free space.
- Middle: folder columns, left to right. `~` (ranger's `set viewmode!`) cycles columns, list and grid. Grid folders show photo mosaics.
- Right: preview with size, dates and permissions.
- Top bar: back, forward, path, view buttons. Bottom: counts and size.

**Previews**

| File | How |
|---|---|
| PNG | Kitty reads the file by path. Nothing is decoded in `banger` |
| JPEG, WebP, GIF, BMP | Shared thumbnail cache if fresh, otherwise decode with Blood `image`, turn upright, cache |
| HEIC, video, PDF | `heif-convert`, `ffmpeg` (halfway frame), `pdftoppm` page 1, into the cache |
| JSON | `bjq -C .` up to 2 MiB, otherwise `bbat` |
| Markdown | `bmd --width COLUMNS` |
| Other code | `bbat -pp --color=always -r 1:ROWS`; languages it lacks use `bat --color=always --style=plain --paging=never` |
| Folder | Its listing |
| Archive | `bsdtar --list`, first 200 names |

**Why it is fast**
1. The first screen draws before sizes and item counts arrive. Only visible rows are drawn.
2. Listing, previews and thumbnails run on background tasks. Each request has a number, and late answers for an old selection are dropped.
3. The next and previous images are sent to Kitty ahead of time, so moving only swaps which one shows. At most 5 stay loaded.

**Two deliberate differences from ranger**
- `:delete` moves to Trash with `gio trash`, after a prompt. Ranger deletes for good. `:delete!` does that here, and always asks.
- `eval` runs only the known patterns. `banger --check-config` lists any line it cannot run.

**Limits in version 1:** images need kitty outside tmux. No right-click menus. X11 only is tested.

### Targets (checked by `scripts/bench`; measured 2026-12-24)

| Measure | Limit |
|---|---|
| `banger` start to first frame, 155-PNG screenshots folder | 50 ms |
| `/usr/bin` (3,558 entries) listed and sorted by date | 50 ms |
| Generated 100,000-file folder, first screen | 300 ms |
| Key press to frame written, 95th percentile | 8 ms |
| Preloaded image swap, key press to bytes written | 10 ms |
| Code preview, 120 lines | 30 ms |
| `banger-gui` start to first frame | 300 ms |

Measured in a 160x45 tmux pane on 12 cores at load 7.3, 10 runs per row and 20 key presses:
start 17.3 ms, `/usr/bin` sort 33.9 ms median (60.0 ms worst), 100,000-file first screen
415.1 ms (**missed** the 300 ms limit), key press p95 4.59 ms, code preview 24.9 ms.
Image swap and the window's first frame are SKIP: the harness cannot observe them.

## Contract

Bootstrap commits these as `core/types.blood`, plus a stub for every signature in the cards. **The committed files win over this plan.** Blood syntax below is unverified until `blood check` passes on it.

```blood
namespace bangercore

@derive(Copy, Eq, Show) pub enum Kind { File, Dir, LinkFile, LinkDir, LinkBroken, Other }
@derive(Copy, Eq, Show) pub enum SortKey { Natural, Basename, Size, Mtime, Ctime, Atime, Type, Extension, Random }
@derive(Copy, Eq, Show) pub enum ViewMode { Columns, List, Grid }
/// `code` and `mods` use the KEY_* and MOD_* values of Blood's `terminal` package.
@derive(Copy, Eq, Hash, Show) pub struct Key { code: u32, mods: u8 = 0 }

/// `size` is bytes for a file and item count for a folder.
@derive(Eq, Show) pub struct Entry {
    name: str, kind: Kind, size: u64 = 0, mtime_ns: i64 = 0, ctime_ns: i64 = 0, mode: u16 = 0, hidden: bool = false
}
@derive(Eq) pub struct ListOptions {
    sort: SortKey = .Natural, reverse: bool = false, dirs_first: bool = true, ignore_case: bool = true,
    show_hidden: bool = false, hidden_re: str = "", filter: str = ""
}
@derive(Eq, Show) pub enum Step { Pending, Miss, Run { command: str, count: Option<u64>, any: Option<Key> } }
@derive(Eq, Show) pub struct Command { name: str, rest: str, count: Option<u64> }

@derive(Eq, Show) pub enum Op {
    Paste { sources: Vec<str>, into: str, cut: bool, overwrite: bool, append: bool }
    Link { sources: Vec<str>, into: str, hard: bool, relative: bool }
    Rename { from: str, to: str }
    Trash { paths: Vec<str> }
    DeleteForever { paths: Vec<str> }
    MakeDir { path: str }
    Touch { path: str }
    Chmod { paths: Vec<str>, clear: u16, set: u16 }
}
@derive(Eq, Show) pub enum Effect {
    Redraw, Quit { all: bool }, Load { path: str }, Open { paths: Vec<str>, app: str }, Shell { line: str, flags: str }
    Console { text: str, cursor: Option<u64> }, Pager { title: str, text: str }, Run(Op), Notify { text: str, bad: bool }
    Source { path: str }, Pick { dirs_only: bool }, BulkRename { paths: Vec<str> }, SetSetting { name: str, value: str }
    App { command: Command }, Confirm { question: str, op: Op }
}
/// `fg` 0 is the terminal's default; otherwise 0x01RRGGBB.
@derive(Eq, Show) pub struct Span { text: str, fg: u32 = 0, bold: bool = false, italic: bool = false }
pub enum Preview {
    Empty, Message(str), Text { lines: Vec<Vec<Span>>, truncated: bool }
    Image { png: str, width: u32, height: u32 }, Dir { entries: Vec<Entry> }
}
pub struct Column { path: str, entries: Vec<Entry>, cursor: u64 = 0, top: u64 = 0, loaded: bool = false, error: str = "" }
pub struct Tab { path: str, back: Vec<str>, forward: Vec<str> }
pub struct Browser {
    tabs: Vec<Tab>, tab: u64, closed: Vec<str>, columns: Map<str, Column>, marked: Set<str>, tagged: Map<str, str>
    buffer: Vec<str>, cut: bool, visual: Option<u64>, visual_reverse: bool, search: str, options: ListOptions, view: ViewMode, linemode: str
}
```

Packages: `core/` (`bangercore`), `app/tui/` (`banger`), `app/gui/` (`bangergui`). `banger` never links the GPU libraries; `banger --gui` starts `banger-gui`.

## Orchestrator steps (Claude, not a worker)

**`bootstrap`**, before any worker starts:
1. `git init`, copy this plan and the prompt below into `plans/` and `prompts/`, commit `docs(plan): add banger`. Later commits stay local. **Ask user** before creating a remote or pushing.
2. **Ask user** to run `! sudo apt install clang-19 lld-19`. If declined, `conda create -y -p ~/.local/share/blood-clang -c conda-forge clang lld` builds the core and TUI. That recipe made today's `/tmp` compiler. The GUI cards then wait.
3. **Ask user**, then run Blood's `tools/install/install.sh` for 0.0.22 (installs in `~/.blood`, checks SHA-256).
4. Download `wgpu-native` v29.0.1.1 to `~/.local/share/wgpu-native`, check its published digest, write `scripts/cc` from Blood's `pkg/ui/README.md`.
5. Clone Blood at tag `v0.0.22` to the git-ignored `.ref/blood`, so workers can read real APIs. Build `bmd` from it into `~/.local/bin`.
6. Write the workspace, types, stubs, `LICENSE` (MIT), `.gitignore`, `tests/fixtures/` (all generated) and `scripts/check`.
7. Write `docs/ranger-behavior.md` from `man ranger` and black-box runs in a temp folder: paste conflict names, delete prompts, key override order, half-page moves, `[` and `]`, console history.
8. **Go or no-go spikes:** a `tui` window that shows one PNG through Kitty; a `ui` window that renders one image to a PNG file. If the `ui` spike fails after 3 attempts, stop the GUI cards and ask the user.

`scripts/check FILE MIN` runs `blood check`, `blood lint FILE` and `blood test FILE`. It fails if fewer than MIN tests ran, and otherwise prints `PASS FILE N tests`.

**`skill-draft`**, after bootstrap: with Anthropic's `skill-creator`, write `blood-tui` from what the spikes proved, so workers can load it. See the skill section.

## Worker cards

Every card: edit only its file and the sibling `_tests.blood`. Write the listed tests first and see them fail against the stub (`RED`), then make them pass. Done-check is `scripts/check FILE MIN`, expecting `PASS`. "Tests" gives the minimum count and the cases that must be there. Other cards' functions are still stubs in your worktree, so never assert their output. All paths are under the repo root.

### Wave 1: ten in parallel, no dependencies between them

**`rc-config`**: read ranger's config files. File `core/rc.blood`. Commit `feat(core): read ranger config`.
- `pub enum Context { Browser, Console, Pager, Taskview }`, `pub struct Bind { context: Context, chord: str, command: str }` (an empty command means unbind; the app feeds these to `KeyMap` in order)
- `pub struct Config { settings: Map<str, str>, aliases: Map<str, str>, binds: Vec<Bind>, unsupported: Vec<str> }`
- `pub fn load_config(path: str, home: str) -> Config needs { std.sys.Fs } fails { std.sys.IoError }`
- Handles `set`, `setlocal`, `alias`, `map`/`cmap`/`pmap`/`tmap`, their `copy*` and `un*` forms, `source` (with a cycle guard) and `default_linemode`. Translates `eval for arg in "CHARS": cmd("map ...".format(arg))`, the `fm.cut`/`fm.copy(dirarg=...)` forms, `fm.open_console('rename ' ...)`, `fm.ui.console.*`, `fm.ui.taskview.*` and the `bulkrename` conditional into plain commands. Anything else goes in `unsupported` as `file:line: text`.
- Tests (14): comments, `source`, source cycle, `copymap` with several targets, chmod loop makes 6 binds, each `eval` family, unknown `eval` reported, a missing file fails with its path.

**`key-engine`**: chords, counts and prefixes. File `core/keys.blood`. Commit `feat(core): add key engine`.
- `pub fn parse_chord(text: str) -> Vec<Key> fails { std.Malformed }`, `pub struct KeyBuffer { keys: Vec<Key>, count: Option<u64> }`
- `KeyMap.new()`, `KeyMap.bind(mut m: KeyMap, keys: [Key], move command: str)`, `KeyMap.unbind(mut m: KeyMap, keys: [Key])`, `KeyMap.feed(m: KeyMap, mut b: KeyBuffer, k: Key) -> Step`, `KeyMap.hints(m: KeyMap, b: KeyBuffer) -> Vec<(str, str)>`
- `<C-f>`, `<A-1>`, `<S-TAB>`, `<F1>`, `<any>`, `<Space>`, `<allow_quantifiers>`. The last bind wins both ways: `fcf` replaces a bare `f`, and a later bare `f` replaces everything under it.
- Tests (14): each key form, `5j` gives count 5, `<any>` captures, exact beats `<any>`, both override directions, Escape clears, `hints` after `g`, 2,000 binds.

**`command-parser`**: command lines and macros. File `core/command.blood`. Commit `feat(core): parse commands`.
- `pub fn parse_commands(line: str, aliases: Map<str, str>) -> Vec<Command>` (splits `chain`), `pub struct Macros { file: str, dir: str, selection: Vec<str>, buffer: Vec<str>, tagged: Vec<str>, confdir: str, any: str }`, `pub fn expand_macros(line: str, m: Macros, quote: bool) -> str fails { std.NotFound }`
- `%f %d %s %p %c %t %confdir %rangerdir %space %any %%`. With `quote`, every path is single-quoted for `sh`.
- Tests (12): quotes, spaces, a newline and a leading `-` in names, `%%`, an empty selection fails, nested alias, alias loop stops.

**`dir-listing`**: list and sort. File `core/listing.blood`. Commit `feat(core): list and sort folders`.
- `pub fn list_dir(path: str, o: ListOptions) -> Vec<Entry> needs { std.sys.Fs, std.sys.Process, std.tasks.Tasks } fails { std.sys.IoError }`, `pub fn sort_entries(mut es: Vec<Entry>, o: ListOptions)`, `pub fn count_items(path: str) -> Option<u64> needs { std.sys.Fs }`, `pub fn human_size(bytes: u64) -> str`
- Metadata is read in parallel chunks of 256. A file that vanishes mid-listing is skipped. Atime calls `stat --printf '%X\n' --` in batches of 500. `hidden_re` uses Blood's `regex` package.
- Tests (14): natural order `2 < 10`, each sort key, reverse keeps folders first, hidden pattern, broken link, no permission, `human_size` gives `131 B`, `47.7 K`, `558 K`, `1.81 M`.

**`browser-state`**: movement, marks, tabs, history. File `core/browser.blood`. Commit `feat(core): add browser state`.
- `Browser.new(path: str, move o: ListOptions) -> Browser`; methods `selected() -> Option<Entry>`, `selection() -> Vec<str>` (marks, or the cursor file), `move_by(delta: i64, page: u64)`, `move_to(index: i64)`, `enter() -> Option<str>`, `leave()`, `go(path: str)`, `history(delta: i64)`, `parent_step(delta: i64)`, `toggle_mark(all: bool)`, `clear_marks()`, `visual(reverse: bool)`, `tab_open(path: str)`, `tab_close()`, `tab_step(delta: i64)`, `tab_restore()`, `find_next(text: str, forward: bool) -> bool`, `put_column(move c: Column)`
- Keeps an 8-row scroll margin. A reload keeps the cursor on the same name, or the nearest row if it is gone.
- Tests (16): both ends of the list, empty folder, cursor memory per folder, leaving selects the child, visual range both ways, closing the last tab, reload after delete.

**`file-ops`**: change files safely. File `core/ops.blood`. Commit `feat(core): add file operations`.
- `pub struct Progress { done: u64, total: u64, path: str }`, `pub fn run_op(op: Op, cancel: std.tasks.CancelToken, report: |Progress| -> ()) -> Vec<str> needs { std.sys.Fs, std.sys.Process, std.tasks.Tasks } fails { std.sys.IoError }` (returns the paths it created)
- Never overwrites unless `overwrite` is set. A move across drives copies, checks size, then removes the source. A cancelled copy removes its partial file. Refuses to paste a folder into itself. Trash runs `gio trash --`. `append` only means "queue it", which the app does, so `run_op` ignores it. Chmod reads the mode, applies `clear` then `set`, and runs `chmod OCTAL -- PATH`. Conflict names follow `docs/ranger-behavior.md`.
- Tests (16, in `TempDir`): every op, name conflicts, copy into itself, symlink kept as a link, mode kept, cancel leaves no partial file, a source is never removed after a failed copy.

**`icon-map`**: icons for folders and file types. File `core/icons.blood`. Commit `feat(core): add file icons`.
- `pub struct Icon { glyph: u32, color: u32 }`, `pub fn icon_for(name: str, kind: Kind) -> Icon`
- Built from the official Nerd Fonts glyph names. At least 90 extensions, 25 exact names (`Dockerfile`, `Makefile`, `.gitignore`, `package.json`) and 15 folder names (`Downloads`, `Pictures`, `.git`, `src`). Never open `~/.config/ranger/plugins`.
- Tests (8): case-insensitive, exact name beats extension, `a.tar.gz`, no extension, link, every glyph in a private-use range.

**`opener-rules`**: choose the program for a file. File `core/opener.blood`. Commit `feat(core): read rifle rules`.
- `pub fn parse_rifle(text: str) -> Vec<Rule>`, `pub fn choose(rules: Vec<Rule>, path: str, mime: str, c: OpenContext) -> Vec<Choice>`, with `OpenContext { has: Set<str>, x11: bool, terminal: bool }` and `Choice { command: str, label: str, flags: str }`
- Conditions `ext name mime path has X terminal label flag number else !`. Names go to `sh` as arguments, never pasted into the command.
- Tests (12): each condition, negation, order, fork flag, `$EDITOR`, a hostile file name.

**`thumb-store`**: shared thumbnail cache. File `core/thumbs.blood`. Commit `feat(core): add thumbnail store`.
- `pub fn thumb_path(cache: str, abs: str, edge: u32) -> str`, `pub fn thumb_ready(cache: str, abs: str, edge: u32) -> Option<str> needs { std.sys.Fs }`, `pub fn make_thumb(cache: str, abs: str, edge: u32) -> str needs { std.sys.Fs, std.sys.Process } fails { ThumbError }`, `pub fn exif_orientation(jpeg: [u8]) -> u8`
- Freedesktop layout (256 `large`, 512 `x-large`, 1024 `xx-large`), MD5 of the file URI, `Thumb::MTime` checked, atomic write. The URI rule is in Fondly's `src/thumbs.rs`. External tools stop after 10 s. An `edge` of 1024 is used for terminal previews.
- Tests (14): the 7 RFC 1321 MD5 vectors, URI with a space and `é`, stale thumbnail, all 8 orientations, truncated JPEG fails, empty file fails.

**`text-preview`**: highlighted code, JSON and Markdown. File `core/textprev.blood`. Commit `feat(core): add text previews`.
- `pub fn text_preview(path: str, cols: u16, rows: u16) -> Preview needs { std.sys.Fs, std.sys.Process } fails { std.sys.IoError }`, `pub fn parse_sgr(bytes: [u8]) -> Vec<Vec<Span>>`, `pub fn pick_tool(name: str, size: u64) -> Tool`
- Follows the preview table above. Reads at most 512 KiB of output, then stops the tool. A missing tool or a failure shows plain text. Binary files show type and size. All other escape codes are removed.
- Tests (14): SGR reset, 16, 256 and true color, `py`, `json`, `md`, `lua` and unknown pick the right tool, broken JSON falls back, a file with escape codes cannot inject them.

### Wave 2: start as slots free up; these need only the contract

**`places`**: favorites and devices. File `core/places.blood`. Commit `feat(core): read bookmarks and drives`.
- `pub struct Place { label: str, path: str, group: str, free: Option<u64> }`, `pub fn load_places(home: str) -> Vec<Place> needs { std.sys.Fs, std.sys.Process }`, `pub fn load_marks(home: str) -> Map<str, str> needs { std.sys.Fs }`, `pub fn save_mark(home: str, key: str, path: Option<str>) needs { std.sys.Fs } fails { std.sys.IoError }`
- Reads `~/.config/gtk-3.0/bookmarks` (percent-decoded, optional label), `~/.local/share/ranger/bookmarks` (`key:path`), and drives from `df --output=target,avail -B1`, stopped after 1 s so a dead mount cannot hang it. Writing keeps unknown lines.
- Tests (10).

**`console-line`**: the `:` line. File `core/console.blood`. Commit `feat(core): add console line`.
- `pub struct Console { text: str, cursor: u64, history: Vec<str>, at: Option<u64> }`, `Console.apply(mut c: Console, command: str) -> ConsoleResult`, `Console.insert(mut c: Console, text: str)`, `pub fn complete(line: str, names: Vec<str>, settings: Vec<str>) -> Vec<str>`, with `ConsoleResult { None, Close, Execute(str) }`
- Tests (12): word moves, delete forms, history, multi-byte text, `cd` completes folders only.

**`kitty-images`**: draw images in kitty. File `app/tui/kitty.blood`. Commit `feat(tui): draw kitty images`.
- `pub fn send(mut out: std.bytes.Bytes, id: u32, png: str)`, `show(mut out: std.bytes.Bytes, id: u32, col: u16, row: u16, cols: u16, rows: u16)`, `hide(mut out: std.bytes.Bytes, id: u32)`, `free(mut out: std.bytes.Bytes, id: u32)`, `pub fn fit(w: u32, h: u32, cols: u16, rows: u16, cell_w: u16, cell_h: u16) -> (u16, u16)`, `pub struct ImageRing` (5 slots, oldest freed first)
- Send: `ESC _G a=t,f=100,t=f,q=2,i=ID;BASE64(path) ESC \`. Show: save cursor, move, `a=p,i=ID,p=1,c=,r=,C=1,q=2`, restore cursor. Reference: `https://sw.kovidgoyal.net/kitty/graphics-protocol/`.
- Tests (12): exact bytes for each call, wide, tall and small images never scale up or overflow, ring eviction frees.

**`tui-view`**: draw the terminal screen. File `app/tui/view.blood`. Commit `feat(tui): draw the browser`.
- `pub fn draw(b: bangercore.Browser, p: bangercore.Preview, c: Chrome, mut v: tui.View<Msg>)`, `pub fn preview_area(cols: u16, rows: u16) -> ui.tokens.Area`, with `Chrome { user: str, host: str, console: Option<bangercore.Console>, hints: Vec<(str, str)>, message: str, bad: bool, progress: Option<bangercore.Progress> }`
- Colors come from `tui.Color.ansi(n)` or stay unset, so the terminal's palette applies. Only the selected row has a background.
- Names go through `text_untrusted`. Long names shorten in the middle and keep the extension.
- Tests (12, `tui.TestApp`): 3 columns at 160x45, 2 at 70 wide, "too small" at 20x5, marks, empty and denied folders, wide characters, 100,000 entries draw only visible rows.

**`gui-images`**: image textures for the window. File `app/gui/images.blood`. Commit `feat(gui): add image pool`.
- `pub struct ImagePool`, `ImagePool.want(mut p: ImagePool, paths: [str], edge: u32)`, `ImagePool.get(p: ImagePool, path: str) -> Option<ui.ImageId>`, `ImagePool.pump(mut p: ImagePool, mut w: ui.Window, budget: u64) needs { ui.WindowHost }`
- At most 256 MiB, oldest unseen freed first, at most 4 uploads a frame, visible tiles first.
- Tests (10).

**`gui-sidebar`**: `app/gui/sidebar.blood`, `pub fn sidebar(places: Vec<bangercore.Place>, here: str, mut v: ui.View<Msg>)`. Groups, icons, free space, current place highlighted. Tests (6). Commit `feat(gui): add sidebar`.

**`gui-columns`**: `app/gui/columns.blood`, `pub fn columns(b: bangercore.Browser, mut v: ui.View<Msg>)` and `pub fn list(b: bangercore.Browser, mut v: ui.View<Msg>)`. Uses `v.list` so only visible rows are laid out. List view has Name, Size, Modified; a header click sorts. Tests (8). Commit `feat(gui): add columns and list`.

**`gui-grid`**: `app/gui/grid.blood`, `pub fn grid(b: bangercore.Browser, pool: ImagePool, tile: f32, mut v: ui.View<Msg>)` and `pub fn mosaic(n: u64, w: f32, h: f32) -> Vec<ui.Rect>`. Folder tiles show up to 5 photos, as in Fondly's `src/mosaic.rs`. Tests (10): mosaics for 0 to 5 photos fill the tile without overlap. Commit `feat(gui): add photo grid`.

**`gui-inspector`**: `app/gui/inspector.blood`, `pub fn inspector(e: Option<bangercore.Entry>, p: bangercore.Preview, image: Option<ui.ImageId>, mut v: ui.View<Msg>)`. Image or highlighted text, then path, size, dates, permissions. Tests (6). Commit `feat(gui): add inspector`.

### Wave 3a: parts of the apps that need nothing unmerged

Each file is new, so there is no stub. Each worker makes the file and its `_tests.blood`.

**`cli-args`**: the command line. File `app/tui/cli.blood`. Commit `feat(tui): read command line options`.
- `pub struct Args { path: str, selectfile: str, choosefile: str, choosedir: str, cmds: Vec<str>, gui: bool, check_config: bool, list: bool, json: bool }`, `pub enum Parsed { Run { args: Args }, Print { text: str }, Bad { text: str } }`, `pub fn parse_args(argv: Vec<str>) -> Parsed`, `pub fn list_json(es: Vec<bangercore.Entry>) -> str`, `pub fn list_text(es: Vec<bangercore.Entry>) -> str`, `pub fn config_report(c: bangercore.Config, json: bool) -> str`
- Flags: `[PATH]`, `--selectfile=F`, `--choosefile=F`, `--choosedir=F`, `--cmd=C` (repeats), `--gui`, `--check-config`, `--list`, `--json`, `--help`, `--version`. Each value also works as the next word. `--` ends options. `--json` needs `--list` or `--check-config`. A mistake gives `Bad` with one line that says how to fix it. Text output drops control characters from names; JSON escapes them.
- Tests (14).

**`search-rules`**: ranger's `scout`. File `core/scout.blood`. Commit `feat(core): search and filter like scout`.
- `pub struct Scout { auto_open: bool, open_on_enter: bool, filter: bool, glob: bool, ignore_case: bool, keep_open: bool, letters: bool, mark: bool, unmark: bool, permanent: bool, regex: bool, smart_case: bool, as_you_type: bool, invert: bool, pattern: str }`, `pub fn parse_scout(rest: str) -> Scout`, `pub fn scout_matches(s: Scout, names: Vec<str>) -> Vec<bool>`, `pub struct ScoutResult { filter: Option<str>, open: bool, close: bool, found: u64 }`, `pub fn run_scout(mut b: Browser, s: Scout, entered: bool) -> ScoutResult`
- Flags are listed in `docs/ranger-behavior.md`. A pattern may hold spaces. A broken regular expression matches nothing and never crashes. `run_scout` moves the cursor to the first match at or after it, and marks or unmarks matches.
- Tests (16), with the live aliases `-prt`, `-aeit`, `-mr`, `-Mr`, `-rs`, `-rts`, `-aefklst`.

**`launch-plan`**: how to open files. File `core/launch.blood`. Commit `feat(core): plan how files open`.
- `pub struct Launch { line: str, args: Vec<str>, fork: bool, pager: bool, wait: bool, terminal: bool, silent: bool }` (`line` runs as `sh -c LINE banger ARG...`), `pub fn plan_open(rules: Vec<Rule>, paths: Vec<str>, mime: str, app: str, c: OpenContext) -> Option<Launch>`, `pub fn plan_shell(line: str, flags: str) -> Launch`, `pub fn rifle_tools(rules: Vec<Rule>) -> Vec<str>`, `pub fn found_tools(names: Vec<str>, path_env: str) -> Set<str> needs { std.sys.Fs }`, `pub fn mime_of(path: str) -> str needs { std.sys.Process }`
- `app` is empty (first rule that fits), a number (that entry), a label, or a program name with rifle flags such as `evince f`. Rifle flags `f r t` and shell flags `-f -p -s -w -t`; an uppercase flag turns the lowercase one off. `mime_of` runs `file --mime-type -b -L --` and stops after 2 s.
- File names only ever reach the shell as `"$@"` arguments. Tests (16) run a hostile name through a real `sh` in a TempDir.

**`user-data`**: tags, history and copied text. File `core/userdata.blood`. Commit `feat(core): keep tags and history`.
- `pub fn load_tags(text: str) -> Map<str, str>`, `pub fn tags_text(tags: Map<str, str>) -> str`, `pub fn save_text(path: str, text: str) needs { std.sys.Fs } fails { std.sys.IoError }` (atomic, keeps the mode, follows a symlink), `pub fn load_history(text: str, max: u64) -> Vec<str>`, `pub fn history_text(lines: Vec<str>, max: u64) -> str`, `pub fn yank_text(what: str, paths: Vec<str>) -> str`, `pub fn copy_text(text: str) needs { std.sys.Process } fails { std.sys.IoError }`
- The `tagged` format is one path a line for the tag `*`, or `X:path` for another tag. Unknown lines are kept. `yank_text` handles `path`, `name`, `dir`, `name_without_extension`. `copy_text` feeds `xclip -selection clipboard` or `xsel -b` through standard input; tests replace the process.
- Banger keeps its own copies in `~/.local/share/banger`; ranger's files are only read. Tests (14).

**`bulk-rename`**: rename many files in an editor. File `core/bulkrename.blood`. Commit `feat(core): rename many files at once`.
- `pub fn rename_list(paths: Vec<str>) -> str`, `pub struct RenamePlan { ops: Vec<Op>, problems: Vec<str> }`, `pub fn plan_renames(paths: Vec<str>, edited: str) -> RenamePlan`
- One name a line. A changed line count, an empty name, two equal targets, a `/` in a name, or a name with a newline in the source is a problem, and then `ops` is empty. Swaps and cycles (`a` to `b`, `b` to `a`) go through one short temporary name. The order never overwrites a file that has yet to move.
- Tests (14), which also run the plan with `run_op` in a TempDir.

**`gui-chrome`**: the bars of the window. File `app/gui/chrome.blood`. Commit `feat(gui): add the bars`.
- `pub struct Bars { can_back: bool, can_forward: bool, console: Option<bangercore.Console>, hints: Vec<(str, str)>, message: str, bad: bool, question: str, progress: Option<bangercore.Progress>, free: Option<u64> }`, `pub fn top_bar(b: bangercore.Browser, s: Bars, mut v: ui.View<Msg>)`, `pub fn bottom_bar(b: bangercore.Browser, s: Bars, mut v: ui.View<Msg>)`
- Top: back, forward, the path as parts that each send `Msg.Go`, tabs when there are 2 or more, and buttons for columns, list and grid. Bottom: the question, else the console with its cursor, else message, progress, item count, size of the marked files, free space. Buttons send `Msg.Run { command }` with a ranger command, or `Msg.View`.
- Tests (10).

**`tui-overlays`**: pager, key hints, tasks and program list. File `app/tui/overlays.blood`. Commit `feat(tui): add pager and overlays`.
- `pub struct Pager { title: str, lines: Vec<Vec<bangercore.Span>>, top: u64, left: u64 }`, `pub fn Pager.apply(mut p: Pager, command: str, page: u64) -> bool` (`pager_move` forms and `pager_close`; true means close), `pub fn draw_pager(p: Pager, mut v: tui.View<Msg>)`, `pub fn draw_hints(hints: Vec<(str, str)>, mut v: tui.View<Msg>)`, `pub struct TaskRow { title: str, progress: bangercore.Progress, failed: str }`, `pub fn draw_tasks(rows: Vec<TaskRow>, cursor: u64, mut v: tui.View<Msg>)`, `pub fn draw_choices(rows: Vec<bangercore.Choice>, mut v: tui.View<Msg>)`
- Only visible lines are drawn. Text from files and tools cannot inject escape codes. Hints use as many columns as fit and say how many are left out.
- Tests (12).

**`make-fixtures`**: generated folders for checks. File `scripts/make-fixtures` (Bash). Commit `test: generate fixture folders`.
- `scripts/make-fixtures DIR [--small|--large]`, `--help`, `--self-test`. Refuses a `DIR` that exists and is not empty. Makes 155 valid PNG screenshots of 1920x1080 with different pictures, a folder with 3,459 entries, with `--large` one with 100,000 empty files, one sample each of `py json md lua rs sh`, JPEGs with all 8 EXIF orientations, a short video, a PDF of 12 pages, a zip, and hostile names (spaces, quotes, `;`, leading `-`, newline, `%s`, wide characters, 255 bytes), a broken link, a link loop and a FIFO. The same input always gives the same files. Skips a sample whose tool is missing and says so.
- `--self-test` makes the small set in a temporary folder, checks counts and formats with `file`, removes it, and prints `PASS make-fixtures N checks`. The done-check is `scripts/make-fixtures --self-test`, with `shellcheck` clean if it is installed. `--small` finishes in 30 s.

### Wave 3: join the parts (needs waves 1 and 2 merged)

**`command-dispatch`**: `core/dispatch.blood`, `pub fn dispatch(mut b: Browser, c: Command, m: Macros, page: u64) -> Vec<Effect>`. Pure: it changes `Browser` and returns effects, and never touches the disk. Covers every command name in the live config (`docs/ranger-behavior.md` lists them). Tests (30): at least one per command family, unknown command notifies. Commit `feat(core): run ranger commands`.

**`preview-loader`**: folders and previews in the background. File `core/loader.blood`. Commit `feat(core): load previews in background`.
- `Loader.new(cache: str) -> Loader`, `Loader.request(mut l: Loader, path: str, cols: u16, rows: u16, near: Vec<str>) -> u64`, `Loader.load_dir(mut l: Loader, path: str, o: ListOptions)`, `Loader.poll(mut l: Loader) -> Vec<Loaded>`, `Loader.close(...)`, with `pub enum Loaded { Shown { id: u64, path: str, preview: Preview }, Near { path: str, preview: Preview }, Folder { column: Column } }`. None of these touch the disk or wait.
- `Loader.work(...) needs { std.sys.Fs, std.sys.Process, std.tasks.Tasks }` does the work. The app forks it 2 or more times in its scope; it returns after `close`. The worker of this card may choose how the state is shared (`std.sync`).
- `pub fn load_preview(cache: str, path: str, cols: u16, rows: u16) -> Preview needs { std.sys.Fs, std.sys.Process, std.tasks.Tasks }` picks the preview type from the table above. It never fails: an error becomes `Preview.Message`.
- Newest request first, then folders, then neighbours. A stale request is dropped before it starts if possible, and never delivered. The same path is not loaded twice at once. At most 5 finished previews are kept, and dropped when the file's date changes.
- Tests (12): 50 fast requests deliver only the last; each preview type; close with work waiting returns.

**`tui-app`**: the terminal app you can run. Files `app/tui/app.blood`, `app/tui/main.blood`. Commit `feat(tui): run the terminal app`.
- `app.blood` holds all state in `pub struct App` and all decisions, and reads no terminal: `app_key(mut a: App, k: bangercore.Key) -> Vec<bangercore.Effect>`, `app_loaded(mut a: App, move r: bangercore.Loaded)`, `app_macros(a: App) -> bangercore.Macros`. `main.blood` holds the loop and runs the effects.
- Loop: `rt.poll_host`, `rt.paint_with_canvas`, `rt.commit`, `rt.flush`, then image bytes through `Host.write`. It sleeps when nothing happens and never redraws an unchanged screen. `rt.set_theme(tui.Theme {})`: the default theme paints a dark background over the wallpaper. Two or more `Loader.work` tasks; the loop never reads the disk itself.
- For `$EDITOR` and shell commands: close the host, run the child, open a fresh host and `Runtime`. The terminal is restored on every exit, also on a failure or a signal.
- Effects done here: `Redraw`, `Quit`, `Load`, `Shell`, `Console`, `Run` (in the background, one at a time, errors shown), `Notify`, `Source`, `SetSetting`, `Confirm` (y/N, any other key is no). `Open` runs `$EDITOR` for text and `xdg-open` for the rest until `launch-plan` is wired. Anything else shows `not wired yet: NAME`.
- Flags from `cli.blood`: all of them, with `--gui` starting `banger-gui`. `--list` and `--check-config` print and stop without a terminal. No terminal on standard input or output gives one clear line and exit 2.
- Tests (16) for `app.blood`, and one real run in a private `tmux` (`tmux -L banger-test-PID -f /dev/null`) with a generated folder and `HOME` in a TempDir.

**`tui-wire`** (after `tui-app` and wave 3a): connect search, opening, tags, history, bookmarks, bulk rename, pager, hints and tasks. Files `app/tui/app.blood`, `app/tui/main.blood`. Commit `feat(tui): connect every command`. Tests (16).

**`gui-app`**: the window you can run. Files `app/gui/app.blood`, `app/gui/main.blood`, `app/gui/theme.blood`. Commit `feat(gui): run the window`.
- `ui.app.Runner` window: sidebar, the chosen view (columns, list, grid), inspector. Keys go through the same `KeyMap` and `dispatch`. State and decisions in `app.blood`, tested without a window. `--headless-render OUT.png [PATH]` draws one frame to a file, without a display.
- The same effects as `tui-app`. Shell commands and `$EDITOR` open in `kitty`. Images decode in the background and only for visible tiles.
- Tests (12).

### Wave 4: prove and ship

**`bench`**: `scripts/bench`, `scripts/make-fixtures`. Prints each target, the measured value and PASS or FAIL, with `--json`. Commit `test: add performance checks`.

**`install-docs`**: `scripts/install`, `README.md`, `packaging/banger.desktop`. Installs to `~/.local/bin` without `sudo` and has `--uninstall`. It never touches the `r` or `ranger` aliases or the i3 config. Commit `docs: add install and readme`.

**`key-parity`** (orchestrator): run the real ranger in a private tmux with a temp data folder, dump its key table through `--cmd`, and compare it with `banger --check-config --json`. Every live bind must match. The dump method is unverified.

## Swarm schedule

| Wave | Cards | At once | Starts when |
|---|---|---|---|
| 0 | `bootstrap`, `skill-draft` | Claude alone | plan approved |
| 1 | 10 core cards | 3 as a prompt trial (`icon-map`, `key-engine`, `text-preview`), then 10 | contract committed |
| 2 | 9 cards | fills free slots, up to 10 | same contract, so no wait for wave 1 to finish |
| 3 | `command-dispatch`, `preview-loader`, then `tui-app`, `gui-app`, then `tui-wire` | 2, 2, 1 | waves 1 and 2 merged |
| 4 | `bench`, `install-docs`, `key-parity` | 2 plus Claude | both apps run |

Nineteen independent cards make 10 workers faster than 5: no card in waves 1 and 2 waits for another.

- **Launch** (`scripts/card` makes the worktree and runs `handoff-sa`), one worktree and one fresh worker per card (model `opendesign/deepseek-v4.1-flash-eco`):
  ```
  scripts/card rc-config
  ```
  Replace `rc-config` with each card ID.
- **Cap:** 10, minus eco workers other sessions run. Drop to 5 on a 429, repeated resets, or 1-minute load above 12.
- **Merge:** Claude alone. Rebase one branch, rerun its done-check, read the diff, reject files outside the card, `git merge --ff-only`, run the full tests, remove the worktree.
- **Failure:** one retry with `--retry-note`. After a second failure Claude finishes the card or stops with an 8-line summary.
- **Contract change:** only Claude edits `core/types.blood`. Affected workers restart from the new commit.

## Worker prompt

Saved as `prompts/banger-card.md`. `{{CARD}}` is the card ID in the launch message.

```prompt
Do card {{CARD}} from plans/banger.md, and nothing else.

1. In the plan, read: Facts, Design, Contract, the "Worker cards" rules, and card {{CARD}}. Then read core/types.blood, your stub file, and docs/ranger-behavior.md if your card names it. Then read .agents/skills/blood-tui/SKILL.md and its references/traps.md.
2. Edit only the card's files and their sibling _tests.blood files. The signatures are fixed. If one cannot work, stop and report why.
3. Blood is newer than your training. Do not guess syntax or APIs. Look them up with `blood guide TOPIC`, `blood map --sig 'NAME.*'`, or grep in .ref/blood (packages in pkg/, examples in apps/bdu and apps/bterm). Open only the parts you need.
4. Write the card's tests first. Run them and confirm they fail because the stub is empty. Then write the least code that passes.
5. Run the card's done-check. Never weaken or delete a test to pass. After three failed attempts at one step, stop and report.
6. Commit only your files, with the card's commit subject. Do not push, fetch, rebase or merge. This overrides any general instruction to push.

License rule: this project is MIT. Never open ranger's or ranger_devicons' source, including /usr/lib/python3/dist-packages/ranger and ~/.config/ranger/plugins. `man ranger` is fine.
Safety rule: tests write only in TempDir or MemFs. Never change, copy or name the user's real files in tracked files. Install nothing.

Report: status, files changed, each command with its exit code, the PASS line, and risks.
```

- **Target:** DeepSeek V4.1 Flash eco in OpenCode, one fresh process per card, under 50k tokens. *Expert gap:* stale previews, dead mounts and hostile file names. *Raw material:* the live config and Blood's tagged source. *Method:* tests first against fixed signatures. *Outside judge:* `scripts/check`, the real ranger's key table, RFC 1321 vectors.
- **Success criteria:** the card's done-check prints `PASS`, and the commit touches only its files.
- **External context:** referenced by path in step 1; not copied.
- **Adapter notes:** steps are numbered and short for a small model. `handoff-sa` sends only the plan path and card ID, so the plan's first line points here.
- **Eval set (prepared, not run):** `icon-map` (easy), `key-engine` (logic), `text-preview` (subprocess). Launch these three first. If two fail for the same reason, fix the prompt before launching the rest.
- **Optimization log:** added the lookup rule because Blood postdates the model, and the license rule because of MIT. Rejected one prompt per card.
- **Residual risks:** a small model may write Rust-like Blood. The skill draft and `.ref/blood` reduce that, and do not remove it.

## The `blood-tui` skill

Drafted here in `.agents/skills/blood-tui/`, because linux-config takes a skill only after `skill-audit` passes. It then moves to linux-config `dot_agents/skills/blood-tui/`: `SKILL.md`, `references/kitty-images.md`, `references/traps.md`, and `assets/starter/` (a workspace with a CLI, `--json`, a TUI and tests that pass).

1. Draft before wave 1 with `skill-creator`. It points to `blood guide` instead of repeating it.
2. After wave 3, add the traps workers really hit.
3. Test with `skill-creator`: two small app tasks, each with and without the skill, judged by `blood test`. No clear gain means it is not kept.
4. Pass the `skill-audit` gate, then record it in `docs/skill-admissions.md` and `vetted-skills.md`. Add one line to the `tui` skill: Blood projects use `blood-tui`.
5. Commit only these files. linux-config already has an unrelated `opencode.json` change, which stays untouched. Apply with a scoped `chezmoi apply`.

## Verification (end to end)

1. `scripts/vendor`, then `blood check`, `blood lint` and `blood test`, each with `core app/tui app/gui`: all pass. Without names they also cover Blood's own packages in `pkg/`.
2. `banger --check-config`: every live bind loads, `0 unsupported`. `key-parity` agrees with ranger.
3. `scripts/bench`: every row PASS, or reported as missed with its number.
4. In a real kitty window: open the screenshots folder, hold `j` through 50 images, and screenshot it. Then `5j`, `gg`, `G`, `yy`, `pp`, `dD`, `fcf`, `gt` on generated files.
5. Preview one `py`, `json`, `md`, `lua`, `rs`, `sh` file; each is colored.
6. `banger-gui --headless-render` in all three views, compared by eye with the two reference pictures. Then drive the real window with keys.
7. After quitting, `stty -a` shows `icanon` and `echo`, and no image stays on screen.
8. Kevin uses `banger` beside ranger. `r` and `ranger` stay as they are until Kevin says otherwise.

**Rollback:** `scripts/install --uninstall`. Ranger and its config are never changed. Outside its own files, `banger` writes only ranger's `bookmarks` and the shared thumbnail cache.

## Risks

- Blood is pre-alpha, released today, with known gaps in its ownership checker. The version is pinned, and file changes are tested in temp folders first.
- The GPU build is unproven here. The bootstrap spike decides it before the six GUI cards start.
- Trash on another drive stays on that drive, so it frees no space until emptied.

## Vocabulary

**latency budget**: the most time one action may take, written as a number.
Usage: "Hold the image swap to a 10 ms latency budget."
Your prompt: "Rewrite ranger in Blood with a latency budget of 50 ms to first frame and 10 ms per image swap."

**Miller columns**: folders shown side by side, each step opening the next column to the right.
Usage: "Use Miller columns with a favorites sidebar."
Your prompt: "Optional GUI mode with Miller columns, a favorites sidebar, and my ranger keys."

**behavioral parity**: same visible result for the same input, whatever the code looks like.
Usage: "Prove behavioral parity against ranger's own key table."
Your prompt: "Rewrite ranger in Blood with behavioral parity for every bind in my lc config."

Adopt **latency budget** first: it turns "nice and fast" into something the swarm can fail.

## Progress

- [x] Wave 0: `bootstrap`, `skill-draft`
- [x] Wave 1: `rc-config`, `key-engine`, `command-parser`, `dir-listing`, `browser-state`, `file-ops`, `icon-map`, `opener-rules`, `thumb-store`, `text-preview`
- [x] Wave 2: `places`, `console-line`, `kitty-images`, `tui-view`, `gui-images`, `gui-sidebar`, `gui-columns`, `gui-grid`, `gui-inspector`
- [x] Wave 3: `command-dispatch`, `preview-loader`, `cli-args`
- [x] Wave 3a: `search-rules`, `launch-plan`, `user-data`, `bulk-rename`, `gui-chrome`, `tui-overlays`, `make-fixtures`
- [x] `tui-app`, `gui-app`
- [ ] Apps: `tui-wire` (code and 784 tests pass; manual key pass still unrecorded)
- [x] Wave 4, first part: `install-docs`
- [ ] Wave 4: `bench`, `key-parity`, `blood-tui` tested and admitted
- [ ] `bench`: measured; 100,000-file first screen misses 300 ms at 415 ms median

