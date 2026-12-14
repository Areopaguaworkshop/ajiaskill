---
name: open-html-in-browser
description: Use right after building a local HTML artifact — an archify explainer or diagram, an answer-me-with-html page, an exported report — whenever the user should actually see it. Opens the page in the user's real browser through the bsk browser skill, confirms it rendered and is on screen, and leaves the tab open. Also use when the user says "open it", "show me the page", "open in browser" or "render it".
license: MIT
---

# open-html-in-browser

Every HTML artifact ends open in the user's browser, not as a path in the reply. `bsk` opens it in their real profile, so it renders with their fonts, themes and logins. Navigation is not success: the user must be able to see the window.

## When

Run after the builder reports success: `archify.mjs finalize` / `deliver`, `am` for answer-me-with-html, or any local `.html` file the user asked for. Do not run it for a draft the user has not asked to see, and do not re-open after a panel patch inside the same turn — one open per artifact.

## Steps

1. Check for a browser. `bsk browsers` lists connected instances. Empty output means no extension is attached; go to Fallbacks.
2. Open by absolute URL in one command: `bsk open "file:///abs/path/page.html" --focus --json`. Keep `session_id`, `tab_id`.
3. Confirm it rendered: the returned VOM starts with `RootWebArea "<page title>"`. No snapshot, no success.
4. Confirm the user can see it, not just that Chrome loaded it:
   - Linux with Hyprland: `hyprctl activewindow -j` must show the page title, and the window's `workspace.name` must equal `hyprctl activeworkspace -j`'s `name`.
   - Wrong window focused (a blank `New Tab` is common when Chrome has several windows): `hyprctl dispatch "hl.dispatch('focuswindow', {address = '0x…'})"`, or close the stray window.
   - Window too small for a diagram: `bsk window resize --session <id> --width 1400 --height 900 --observation <top-level observation_id from cooperate sync>`. The bare resize fails without that observation.
   - Other platforms: bring the browser window to the front yourself, then say which window it is.
5. Leave the session open. Do **not** stop it while the user is reading: stopping returns the tab and can take Chrome down with it when the Agent Window was its last window, which looks like "you never opened it".

## Fallbacks

- `no_browser_connected`: the daemon is up but nothing is attached. Run `bsk doctor`. If the extension is installed (`<browser-config>/Default/Extensions/hhcmgoofomhgciiibhipgmgkgnoenaoi`), launch that browser detached — `setsid google-chrome-stable >/dev/null 2>&1 < /dev/null &` — wait about ten seconds, then re-run `bsk browsers` once.
- Chrome gone after a navigation or capture: relaunch it the same way. The page is a tab, not a service; if the browser exits the page is gone.
- Still nothing after one retry: open with the desktop handler, `xdg-open "file:///abs/path/page.html"`, and say in one line that bsk was unavailable. Never claim the page opened in the browser when it went to the default handler.
- `bsk` missing entirely: `xdg-open` only, and mention it once.

## Rules

- Absolute path, always `file:///…`; a relative path fails or opens the wrong directory.
- One action per sync: navigate, sync, then act. Refs go stale after navigation.
- Do not paste the sync observation into the reply. The page is the answer.
- Do not stop the session, restart the shared daemon, delete `~/.bsk` runtime files, or switch browser backends to force a connection.

## Report

One line: `Opened [<page title>](file:///abs/path/page.html) in <browser>.` Say where the window is when it may not be obvious, and name the fallback only when the primary path failed.
