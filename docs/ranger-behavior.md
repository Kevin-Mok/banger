# How ranger behaves

Observed on 2026-12-24 by running the installed ranger in throwaway folders. Its source was not read.
Items marked "man" come from `man ranger`. Anything marked "ours" is a deliberate difference.

## Names and pasting

| Action | Result |
|---|---|
| `yy pp` on `a.txt` in the same folder | `a.txt_`, then `a.txt_0`, then `a.txt_1` |
| The same on `noext`, `.hid`, `a.tar.gz`, `dir` | `noext_`, `.hid_`, `a.tar.gz_`, `dir_`, then `dir_0` |
| `dd pp` in the same folder | the file becomes `a.txt_` |
| `po` (overwrite) onto itself | nothing changes |
| `pl` | `a.txt_`, a link to the absolute path |
| `pL` | `a.txt_`, a link to the relative path (`a.txt`) |

The rule: add `_` to the full name. If that is taken, add `_0`, `_1` and so on instead.

## Deleting (`confirm_on_delete multiple`)

`dD` opens the console with `delete`. After Enter:

| Selection | Result |
|---|---|
| one file, or one empty folder | deleted at once |
| one folder with something in it | asks `Confirm deletion of: full (y/N)` |
| two or more marked | asks `Confirm deletion of: a.txt, b.txt (y/N)` |

Ours: `delete` asks in the same cases and for every folder (the listing does not know which are empty), then moves to Trash. `delete!` always asks, then deletes for good.

## Keys

- The binding read last wins. `zq` then `zqa`: only `zqa` works. `zwa` then `zw`: only `zw` works.
- An exact key beats `<any>`. With `X<any>` and `Xb`, pressing `Xb` runs the exact one.
- `%any` is the captured key.
- After a prefix such as `g`, every possible next key is listed with its command.

## Moving (30-row terminal, 28 rows of files, `scroll_offset 8`)

| Keys | Result |
|---|---|
| `J` / `K`, `<C-d>` / `<C-u>` | half a page: 14 rows |
| `<C-f>` / `<C-b>` | a full page: 28 rows |
| `2J` | two half pages |
| `7G` | the row with index 7, counted from 0 (the 8th file) |
| `50%` | the row half way down |
| `]` / `[` | the next / previous folder of the parent, without leaving the current level |
| `H` / `L` | back / forward in history |

Near an edge the list scrolls so 8 rows stay visible beyond the cursor. At the ends the cursor goes all the way.

## What is shown

- Title: `user@host /path/to/folder/` then the selected name in bold.
- Sizes: `2 B`, `600 B`, `47.7 K`, `558 K`, `1.81 M`. Three significant digits, base 1024.
- A folder shows its number of items. A link shows `->` before the size of its target; a broken link shows the length of the link text.
- Status, left: `-rw-rw-r-- 1 kevin kevin 2B 2026-12-24 14:51` (mode, links, owner, group, size, date).
- Status, right: `2.4M sum, 65.7G free  1/11  All`. The last word is `All`, `Top`, `Bot` or a percentage. With marks it is `12B/3  Mrk`.
- Visual mode replaces the mode text with `--VISUAL--`. Marked names are indented by one space.
- Unknown command: ``Command not found: `foo'``.
- The console keeps history: Up shows the last command, including ones that failed.

## Marks, visual mode, macros and sorting

- Marks belong to one folder. In a folder without marks the selection is the file under the cursor.
- In visual mode the range counts as selected at once, together with earlier marks.
- `mark_files toggle=True` also moves the cursor down one row.
- Digits before a key are a count, never keys themselves.
- `%f` and `%s` give bare names, `%d` the full folder.
- Only `chain` splits a line at `;`. In `shell a; b` the shell gets the `;`.
- Copies keep mode and modification time, for files and folders.
- `mtime` and `ctime` sort newest first, `size` largest first. `natural` and `basename` go up and ignore case. Folders come first.
- Sizes drop trailing zeros: `2 K`, `1.5 K`, `9.99 K`, `100 K`, `977 K`.

## Commands the live config uses

Moving: `move`, `move_parent`, `cd`, `history_go`, `traverse`, `jump_non`, `enter_bookmark`, `set_bookmark`, `unset_bookmark`.
Tabs: `tab_new`, `tab_open`, `tab_close`, `tab_move`, `tab_restore`.
Marking: `mark_files`, `toggle_visual_mode`, `change_mode`, `tag_toggle`, `tag_remove`.
Files: `copy`, `cut`, `uncut`, `paste`, `paste_symlink`, `paste_hardlink`, `paste_hardlinked_subtree`, `delete`, `rename`, `rename_append`, `bulkrename`, `mkdir`, `touch`, `chmod`, `yank`, `compress`, `extracthere`.
Opening: `edit`, `edit_file`, `my_edit`, `open_with`, `draw_possible_programs`, `display_file`, `shell`, `terminal`.
Finding: `scout` and its aliases, `search_next`, `fzf_select`, `fzf_locate`, `fzf_bring`, `filter`.
Settings: `set`, `setlocal`, `linemode`, `source`, `chain`, `alias`.
Screen: `redraw_window`, `reload_cwd`, `reset`, `help`, `display_log`, `get_cumulative_size`, `console`, `abort`, `quit`, `quitall`, `exit`.
Pager and tasks: `pager_move`, `pager_close`, `taskview_open`, `taskview_move`, `taskview_close`.

Command arguments look like `move up=1`, `move down=0.5 pages=True`, `move to=0`, `cut mode=add`, `paste overwrite=True`, `search_next order=size`.

Kevin's own commands: `fzf_select` picks a file below the current folder and goes to it. `fzf_locate` does the same from the locate database. `fzf_bring` moves the picked file here. `compress NAME` packs the selection into an archive. `extracthere` unpacks the copied archives here.

`scout` flags (man): `-a` open automatically when one match is left, `-e` open on Enter, `-f` filter, `-g` pattern is a glob, `-i` ignore case, `-k` keep the console open, `-l` letter skipping, `-m` mark, `-M` unmark, `-p` permanent filter, `-r` pattern is a regular expression, `-s` smart case, `-t` apply while typing, `-v` invert.

`shell` flags (man): `-f` run in the background, `-p` show output in the pager, `-s` silent, `-w` wait for Enter afterwards, `-t` run in a new terminal.
