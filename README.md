# FFXIV plugins

![License: AGPL-3.0-or-later](https://img.shields.io/badge/license-AGPL--3.0--or--later-blue) ![.NET](https://img.shields.io/badge/.NET-10-512bd4?logo=dotnet&logoColor=white) ![Dalamud](https://img.shields.io/badge/Dalamud-API%2015-6f42c1)

Dalamud plugins for Final Fantasy XIV. One repo, one solution, one plugin per
folder under `src/` - they share the Dalamud API pin, the build, and the plugin
repository manifest, so a Dalamud API bump is a one-line change for all of them.

| Component                                         | What it does                                                  |
|---------------------------------------------------|---------------------------------------------------------------|
| [Scenariometer](src/Scenariometer)                | MSQ progress and a time-to-finish estimate from your own pace |
| [Scenariometer.Umbra](src/Scenariometer.Umbra)    | The same numbers as an Umbra toolbar widget                   |

**These are distributed from this repository, not through the official Dalamud
plugin repository.** See [Installing](#installing), and read
[Written with AI](#written-with-ai) before you decide to install anything that
runs inside your game process.

## Scenariometer

Answers "how much Main Scenario is left, and how long will that take *me*".

- Progress per expansion and overall, read straight from the game's completed
  quest state - no manual check-off, and it is correct the moment you install it.
- The estimate uses your own measured pace, not a guide's average: the median
  play time over your last 30 MSQ quests, with a band around it.
- Only play time counts. The clock stops at the login screen and (optionally)
  while you are flagged AFK, and a quest that took absurdly long - you went and
  did a raid night in the middle - is logged but left out of the pace.
- Optionally takes a target date and turns it into "do N quests today", with a
  cumulative plan: overshoot today and tomorrow asks for less.
- Per character, stored locally in the plugin's config directory. Nothing leaves
  your machine.

Commands: `/msq` (window), `/msq config`, `/msq reset`, `/msq debug sections`.

## Umbra widget

[Umbra](https://github.com/una-xiv/umbra) users can put the same numbers on the
toolbar: quests done, percent, time left, today's goal or how you stand against
the plan on the label, and a progress bar for the MSQ, the current expansion or
today.

**Left click opens a popup that mirrors the plugin window** - the current quest
over the overall bar, your pace and what is left, the target-date plan, and a bar
per expansion - and each of those four sections can be switched off. Pausing and
resuming lives in its footer. **Right click** opens the plugin window itself.

It is a **separate DLL, loaded by Umbra rather than by Dalamud** - that is how
Umbra plugins work. The plugin does the measuring; the widget only displays what
the plugin reports over Dalamud IPC, so **both halves have to be installed**. With
the plugin missing the widget greys out and says so rather than showing numbers.

The two are versioned together. A widget and a plugin from different releases will
refuse to talk and tell you to update both, rather than quietly reporting
something wrong.

## Installing

### The plugin

Add this as a custom repository in Dalamud
(`/xlsettings -> Experimental -> Custom Plugin Repositories`):

```
https://raw.githubusercontent.com/BrainInBlack/FFXIVPlugins/main/repo.json
```

Then install **Scenariometer** from `/xlplugins`. It updates through Dalamud from
then on, like any other plugin.

### The Umbra widget

Only if you use Umbra. In Umbra: `Settings -> Plugins`, and tick the box that
enables custom plugins - Umbra asks for that once, because a widget DLL has the
same access to your machine that any Dalamud plugin does.

Then, **download `Scenariometer.Umbra.dll` from
[Releases](https://github.com/BrainInBlack/FFXIVPlugins/releases) and add it with
"Install from file"**, pointing Umbra at wherever you saved it.

Umbra can also install from a GitHub repository - owner `BrainInBlack`, repository
`FFXIVPlugins`. That works, and it will check for updates on its own, but it pulls
*every* asset from the latest release, including the plugin archive it has no use
for. The file method is tidier.

Finally, add the **MSQ Progress** widget to a toolbar.

## Written with AI

**Most of the code in this repository was written by Claude (Anthropic), working
from my direction.** That is worth stating plainly, because a Dalamud plugin runs
inside your game process with full access to your machine, and you should know
what you are installing.

What that means concretely:

- Every design decision, and every rejection of one, was mine. The architecture,
  the measurement approach, and the way the UI reads were specified and revised by
  a human across many iterations.
- Every change was tested in a live client before it landed. Nothing here was
  written blind and shipped.
- The code has been through several review passes - correctness, API usage checked
  against Dalamud's own documentation and source, and a pass over licensing.
- The comments are unusually dense on purpose. Where something looks like it could
  be simpler, the comment usually says which simpler thing was tried and why it
  did not work.

**This is not in the official Dalamud plugin repository, and it is not going to
be.** That repository has an AI policy which requires disclosure and reserves
rejection for heavily AI-written submissions; rather than argue the edges of it,
these plugins are distributed from here. If you would rather only run plugins that
have been through the official review process, that is an entirely reasonable
position and you should not install this.

The source is public precisely so the claim above can be checked rather than
taken on trust.

## Building

Requires the .NET SDK from `global.json` and a local Dalamud install, which the
build resolves through `DALAMUD_HOME` (XIVLauncher's `addon/Hooks/dev` on
Windows). Windows only in practice - the plugin targets `net10.0-windows` and can
only be exercised against a live game client.

```bash
dotnet build -c Release
```

Release builds run DalamudPackager, which produces the installable zip under
`src/Scenariometer/bin/Release/`.

**Building the solution also builds the Umbra widget**, which needs Umbra's
assemblies - from an installed copy, or from
[umbra-dist](https://github.com/una-xiv/umbra-dist). Set `UMBRA_HOME` (or
`-p:UmbraLibPath=`) if Umbra is not installed in the default XIVLauncher location.
On a machine without Umbra, build the plugin alone:

```bash
dotnet build src/Scenariometer/Scenariometer.csproj -c Release
```

There is **no CI**, deliberately. A build that cannot load the plugin into a
running game has not shown much, and that is the only test that matters here.
Everything is built and exercised by hand against a live client.

The plugin icon is generated - `python scripts/make-icon.py` re-renders
`src/Scenariometer/images/icon.png` from the script (stdlib only, nothing to
install). Change the script, not the PNG.

To run a build in-game, add the built folder under Dalamud's
`Settings -> Experimental -> Dev Plugin Locations`.
[docs/FIRST-BUILD.md](docs/FIRST-BUILD.md) is the bring-up runbook for a machine
that has never built this before.

## Releasing

Nothing about this is automated, and three of the steps fail silently if you get
them wrong - the notes on each say how.

1. **Bump the version in three places, together:** `<Version>` in both csprojs and
   `AssemblyVersion` in `repo.json`. Dalamud compares the version in `repo.json`
   against the one inside the zip, and will not offer an update if they disagree.
2. **Move `## [Unreleased]` in `CHANGELOG.md`** to the new version, and add the
   link definitions at the bottom of the file. Those use the **tag** name, so
   whatever you tag has to match what you write there.
3. **Clean Release build**, then load it in game and exercise what changed. There
   is no CI; this is the only test there is. If KamiToolKit moved, update its version
   and commit in `src/Scenariometer/NOTICE.txt` - the zip has to name the source of
   the library it ships.
4. **Tag the release commit on `main`.** Annotated, so it gets signed.
5. **Create the GitHub release with a name that has never been used before.**

   This one matters more than it looks. Umbra tracks third-party widget updates by
   comparing the stored string against the **release name** - not the tag, not the
   assembly version. It records exactly what you typed in the release title, and
   treats the widget as current for as long as that string matches. Reuse a title
   and Umbra will never offer the update to anyone, with no error anywhere.
   `Scenariometer - 1.0.0` was the first; keep the version in the title.

6. **Attach both artifacts, under these exact names:**

   - `latest.zip` - the DalamudPackager output, from
     `src/Scenariometer/bin/Release/Scenariometer/`. The name is not decorative:
     the three `DownloadLink*` fields in `repo.json` resolve
     `releases/latest/download/latest.zip` by filename. If you re-upload, delete
     the old asset first - GitHub renames a colliding upload to `latest-1.zip`
     rather than replacing it, and the install link then 404s.
   - `Scenariometer.Umbra.dll` - the widget, as its own asset rather than inside
     the archive, so Umbra can be pointed straight at it.

Umbra's repository installer downloads *every* `.dll` and `.zip` asset from the
latest release, so it also pulls `latest.zip`, extracts it, and tries to load the
Dalamud plugin as an Umbra widget. That fails and is skipped - two warnings in the
log, nothing broken. It is expected, not a symptom.

## License

**[AGPL-3.0-or-later](LICENSE)**, for the plugin and the Umbra widget alike. Both are
built on AGPL libraries - KamiToolKit for the plugin's windows, Umbra and Una.Drawing
for the widget.

The one exception is `src/Shared`, the IPC contract, which is
**[MIT](src/Shared/LICENSE)** so that other plugins can read the numbers without taking
on the AGPL.

The plugin was MIT up to and including 1.1.1, and those releases stay MIT.
[LICENSING.md](LICENSING.md) explains the change, what it means for redistribution,
and why Umbra's assemblies are referenced but never shipped.

Commons Clause is deliberately not used anywhere here: it is not OSI-approved.

## Contributing

Bug reports and pull requests are welcome. Start with
[CONTRIBUTING.md](.github/CONTRIBUTING.md) for the build and the ground rules, and
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the pieces fit together and
why. Security issues go through the [security policy](.github/SECURITY.md),
privately - not a public issue.

Changes are recorded in [CHANGELOG.md](CHANGELOG.md).

## Status

Working and in daily use, but young, and it has not yet been through a game patch
that broke anything. The parts most likely to need attention on a patch day are
the quest-state reading and the native windows, both deliberately confined to as
few files as possible - `docs/ARCHITECTURE.md` says which.

One thing remains unverified against a live client: whether the game reports your
*own* character as "Away from Keyboard", which is what the optional AFK pause
depends on. It is marked `TODO(verify)` in the source.
