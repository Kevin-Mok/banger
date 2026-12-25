# Banger from Termux

This page explains how to run banger on the PC and use it from Termux on an Android phone over SSH.

banger is not built for Android. Run the binary on the PC; the phone only needs an SSH client and a
terminal. This is the same path the planned `bssh` client will use.

## On the PC

Install once, as the user the phone will log in as:

```sh
cd ~/coding/ranger-blood
scripts/install
```

That puts `banger` in `~/.local/bin`. Confirm it is found in a login shell:

```sh
ssh localhost 'command -v banger'
```

If that prints nothing, add `~/.local/bin` in the login shell's config, or call the binary by full
path:

```sh
~/.local/bin/banger
```

## On the phone

```sh
pkg install openssh
ssh-keygen -t ed25519          # once, if there is no key yet
ssh-copy-id kevin@PC_TAILSCALE_NAME
ssh kevin@PC_TAILSCALE_NAME
```

Then start it on the PC:

```sh
banger
```

## What to expect

- No images. Termux is not Kitty, so PNG previews appear as a short text message. Text, JSON,
  Markdown and code previews still work.
- Small screens. Below 100 columns the parent and current columns take the top half and the
  preview spans the bottom half. Landscape gives the columns and the preview more room.
- Icons are standard Unicode symbols by default (`📁` folders, `📄` files, `📜` code), so they show
  without a Nerd Font. `BANGER_ICONS=nerd` switches to Nerd Font glyphs; Termux then needs a Nerd
  Font, or the icons appear as boxes.
- banger clears the screen on entry. It used to rely on the terminal's alternate screen; Android
  terminal views that ignore that switch kept old shell text under the frame.

## For bssh

When `bssh` starts a session it should:

1. Pass the phone's terminal size at start and on every resize (`rows`, `cols`).
2. Set `TERM=xterm-256color`.
3. Keep the PC-side `PATH` that contains `~/.local/bin`.

Without the size, banger draws only the rows its PTY reports and leaves old scrollback below it.
