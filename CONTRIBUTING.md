# Contributing

Thanks for helping extend this collection. Contributions are welcome for new hotfixes, service
pack information, drivers, and applications for Windows NT 4.0. Please read this before opening
a pull request.

## Before you start

- Open an issue first for anything non-trivial (a new driver, a new category, a restructure) so
  it can be discussed before you do the work.
- Small corrections (a typo, a wrong KB number, a broken link) can go straight to a pull request.

## Submitting a hotfix or update

Hotfixes are listed in [Updates.md](Updates.md) or [SP.md](SP.md), not shipped as separate
downloads from this repo — the file itself is bundled into the release ISO, and the markdown
entry just documents it. To propose one:

1. Confirm it's genuinely for **Windows NT 4.0** (not NT 3.51, 2000, or a later OS) and state
   which service pack level it requires or supersedes.
2. Add a line in the relevant section using the existing format:
   `- KBxxxxxx - One-sentence description of what it fixes.` (or the legacy `Qxxxxxxi` format for
   pre-2003 Knowledge Base articles).
3. Note in the PR description where the file came from (Microsoft Download Center, Wayback
   Machine/archive.org, WinWorld, etc.) so the maintainer can source it for the next ISO build.
4. If it's a security fix, say so and link the advisory if one exists — these get prioritized.

## Submitting a driver

Drivers are documented in [Drivers.md](Drivers.md). To propose one:

1. State the hardware or virtual device it's for (e.g., a specific virtualized chipset, sound
   card, or peripheral).
2. State which platforms you tested it on — VMware Workstation, VirtualBox, PCem, or real
   hardware — and the result (installed cleanly, needed a workaround, didn't work).
3. Confirm the driver is NT 4.0-compatible (not a Windows 2000/XP driver with partial support).
4. Note the source and version/build number of the driver package.
5. Add an entry to the **Included Drivers** list and update the **Compatibility** section in
   [Drivers.md](Drivers.md) to reflect what you tested.

## Submitting an application

Applications are documented in [Apps.md](Apps.md). Follow the same format as existing entries —
name, version number in parentheses, and which category it belongs under (Microsoft Apps,
Internet Explorer, etc.). Note any install-order dependency (e.g., "requires Windows Installer
1.1 first") so it can be reflected in the README's install order.

## Testing expectations

- Test in a disposable VM or snapshot, never on a production system.
- Report the exact NT 4.0 build/service pack level you tested against.
- If something conflicts with an existing item in this collection (e.g., two hotfixes that can't
  coexist), say so explicitly in the PR — that's valuable information even if you can't resolve it.

## Pull request checklist

- [ ] Change is limited to the relevant `.md` file(s) — don't bundle unrelated edits.
- [ ] New entries follow the existing list/table format in that file.
- [ ] PR description states the source of the file and what you tested it on.
- [ ] For anything affecting install order or compatibility, [README.md](README.md) is updated too.

## What this repo doesn't take

- Pirated or unlicensed software unrelated to NT 4.0 system support (OS installers, retail
  application suites, games, etc.).
- Drivers or updates for operating systems other than Windows NT 4.0.
- The actual release ISO as a pull request — ISOs are built and published by the maintainer via
  [Releases](../../releases); contributions are markdown entries describing what should be on it.

If you're unsure whether something fits, open an issue and ask.
