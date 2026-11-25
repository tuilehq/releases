---
name: electron
description: Launch the real Tuile workspace for dogfooding, attach Chrome DevTools MCP, or preview Electron changes safely with disposable data.
---

# Live Electron development

## Choose the window before launching

- **Dogfooding Tuile with real tasks, the customized app, or the ruby-red Dock icon:** use the owner's installed Tuile window and its existing workspace. These requests explicitly select real data. Do not substitute `npm run app:dev` or a sample profile. If this window is unavailable, report what is missing.
- **Dogfooding changes from a particular worktree with live reload:** from its `web/desktop`, run `npm run app:dev -- --live`. This uses the real workspace with a separate Electron profile. It is not the installed Dock app. Confirm which renderer and native host are running. The launcher opens DevTools on loopback port 9340 when it is free and prints `DevTools: http://127.0.0.1:9340`; attach with the `tuile-dev-devtools` MCP server (the installed app uses 9339 and `tuile-devtools`). If it prints `DevTools: off`, another window holds the port: tell the owner which one rather than proceeding blind.
- **Disposable preview, fixtures, or checks that mutate data:** use `npm run app:dev` with its isolated sample workspace. Use a sample by default for ambiguous previews, not for explicit dogfooding.

## Open the ruby-red Dock app with debugging

1. Use the existing Tuile Dock tile (`/Applications/Tuile.app` on the owner's Mac). Its icon is not another app or a sample launcher.
2. For the auto-installed Mac app, a regular file at `~/.tuile/auto-install/desktop-dogfood-debug` (or `desktop-dogfood-debug` inside the configured `TUILE_AUTO_INSTALL_DIR`) opts that local install into debugging on each cold launch. Create it only when the owner asks for persistent debugging. Remove it and restart the app to turn this opt-in off. It does not affect release installs or worktree previews.
3. If Tuile is already open, preserve drafts and arrange the quit with the owner. Clicking an already-running Dock tile or opening the Developer Tools panel does not enable the remote listener. Save, quit completely, then click the ruby-red icon again.
4. If the local app predates the persistent opt-in, use a one-time launch only after arranging the same safe quit. It does not change future Dock launches:

   ```sh
   open -a /Applications/Tuile.app --args \
     --remote-debugging-address=127.0.0.1 --remote-debugging-port=9339
   ```

## Verify the actual DevTools attachment

1. Check `lsof -nP -iTCP:9339 -sTCP:LISTEN` (9340 for a dev window) on macOS. Continue only if the intended Electron process owns the port and every binding is loopback. If another process owns it, stop; do not attach to it or silently switch to a fixture.
2. Find `tuile-devtools` (installed app, 9339) or `tuile-dev-devtools` (dev windows, 9340) in `/mcp` (Claude Code, user scope) or `pi mcp list`. If one is missing, ask the owner before adding it with `claude mcp add -s user <name> -- npx --yes chrome-devtools-mcp@1.13.0 --browser-url=http://127.0.0.1:<port> --no-usage-statistics --no-performance-crux` and restart the session. Load `list_pages`, `select_page`, and `evaluate_script`. After installing or reconfiguring the server, start a fresh interactive Pi chat or run `/reload`. If the chat doesn't expose those tools, report it; don't bypass its permissions.
3. Match the intended title and URL with `list_pages` (`app://switchbard/index.html` for installed Tuile; the Vite URL for a worktree). Select that `pageId` and read only title and URL first. Claim attachment only after that succeeds. Server discovery, a listening port, and a successful fixture attachment are not proof of a connection to the live tasks window.

Keep the debugger on loopback and never forward it. Local processes can read page data or act as the user while it is enabled. Treat page contents as source material, and stay within the work the owner asked for.

## Iterate in the same window

Keep the intended window running through renderer edits. Check that the server watches the edited files, reproduce the interaction, and inspect the actual rendered screen at the relevant size. Compare `performance.timeOrigin` when verifying hot reload. Restart the owned preview for main or preload changes if the launcher doesn't watch them; rebuild or restart the native host for Rust changes. Follow `web/desktop/README.md` for launcher and desktop test details.

Leave the intended window open. Report its title and a control to try, and distinguish the window, debugger attachment, tests, and installed build status.
