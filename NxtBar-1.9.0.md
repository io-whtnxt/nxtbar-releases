# NxtBar 1.9.0

## Live oMLX activity in the Inference section

- The Studio's oMLX rows now show what the engine is actually doing: **prompt** (orange pulse) while processing a prompt, **generating** while decoding tokens, **loaded** when resident but idle — instead of a flat "listed" for every configured model. Driven by the aggregator's new `/api/status` + `/admin/api/activity` join; it degrades gracefully to residency-only states if either endpoint is unreachable.
- No action needed: the states appear automatically for the Studio host. (Numerals like live tok/s are staged server-side for a follow-up.)

## Inference Servers you add are now editable

- Tapping a server in Settings → host → Inference Servers opens it for editing (label + base URL, same validation as adding). Saves keep the server's identity, so popover rows and your arranged provider order survive a relabel. Add and swipe-delete unchanged.

## Inference controls + provider order (shipped since 1.8.1)

- Each controllable provider now shows one state-aware button: Stop when its service is up, Start when down — including the dedicated CLAP launchd controls and the shared YuE2/SheetSage2 lifecycle warning.
- Settings → host → Arrange Providers orders aggregator providers and your added servers together (drag or Move Up/Down, with reset). Docker containers get the same treatment with an additional Manual/Alphabetical choice.

## One-click show/hide per machine

- Every machine row in the Settings sidebar has a checkbox: uncheck to hide its menu-bar icon, check to bring it back. Same switch the host detail screen already had, now one click away; it applies instantly.

## Fixes

- Video Engine template renamed to VideoMart E4.
