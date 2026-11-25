---
summary: Install tuile on a Mac, or build it on Linux.
---

# Install

On a Mac, download the app and drag it to Applications.
On Linux there is no download yet: you build `tuile` from source.

## Mac

tuile runs on Macs with Apple silicon (M1 or newer) and macOS 13 or later.
It is free to download and use, for personal or commercial work.

1. Download [the newest tuile for Mac](https://github.com/tuilehq/releases/releases/latest/download/tuile-macos-arm64.dmg).
   Earlier versions are on [releases](https://github.com/tuilehq/releases/releases).
2. Open the download and drag **Tuile** to Applications.
3. Open **Tuile** from Applications.

The app is signed and notarized.
It includes the `tuile` command and the tools it needs to open your first workspace.
See [Get started](get-started.md) to pick a folder and connect an AI.

### Updates

tuile checks for updates every four hours and downloads them in the background.
An update installs when you click **Update ready** or the next time you quit.
If tuile says it can't update itself, drag it to Applications and open it from there.

## Linux

You can build the `tuile` command and the desktop window from source if you have access to the source repository.
You need Git, a C compiler, tmux, [rustup](https://rustup.rs) and, for the window, Node 24.

1. Clone the repository you were given, and open its folder.
2. Build and install the command:

   ```sh
   cargo build --locked --release -p app-tui
   mkdir -p ~/.local/bin
   install -m 755 target/release/tuile ~/.local/bin/tuile
   tuile --version
   ```

3. Make sure `~/.local/bin` is on your `PATH`.
   That is the whole terminal app.
4. For the window, run `npm ci` and then `npm run app` in `web/desktop`.
   The repository's `docs/INSTALL-LINUX.md` lists the system libraries the window needs, and the Electron setup and sandbox permissions it asks for on newer Ubuntu.

## Optional extras

| For | Install |
|---|---|
| The Git page and pull requests | The [GitHub CLI](https://cli.github.com/), then run `gh auth login` |
| Claude Code or Codex as your agent | The agent itself, signed in as usual |

tuile never asks for your GitHub password and keeps no GitHub token of its own.
It uses the `gh` sign-in you already have.

## Uninstall

Drag **Tuile** from Applications to the Trash.
Your tasks and settings stay in `~/.tuile`; delete that folder too if you want them gone.
See [Your data](your-data.md).
