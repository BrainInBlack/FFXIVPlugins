# Licensing

Everything in this repository is **AGPL-3.0-or-later** ([LICENSE](LICENSE)), with one
exception: `src/Shared` is MIT.

| Path | License | Why |
|---|---|---|
| `src/Scenariometer` | AGPL-3.0-or-later ([LICENSE](LICENSE)) | The Dalamud plugin. Ships KamiToolKit, which is AGPL-3.0. |
| `src/Scenariometer.Umbra` | AGPL-3.0-or-later ([LICENSE](src/Scenariometer.Umbra/LICENSE)) | The Umbra toolbar widget. Umbra is AGPL-3.0. |
| `src/Shared` | MIT ([LICENSE](src/Shared/LICENSE)) | The IPC contract and the wording built on it. Compiled into both. |
| Everything else | AGPL-3.0-or-later ([LICENSE](LICENSE)) | Docs, scripts, the icon generator. |

**Versions up to and including 1.1.1 were released with the plugin under MIT, and they
stay that way.** A license already granted is not withdrawn by a later release. The
change applies from 1.2.0 on.

## Why the plugin is AGPL

The plugin was MIT until 1.1.1, and one dependency decided the change.
[KamiToolKit](https://github.com/MidoriKami/KamiToolKit), which draws its windows,
moved from MIT to AGPL-3.0 on 2026-11-21. The last release before that work, 2.2.66,
still functions, but fixes only land in the AGPL versions - and this is the library
most exposed to a game patch, so freezing it would only have postponed the problem.

`KamiToolKit.dll` ships inside the plugin's zip and the plugin cannot be built without
it, so the two are distributed as one work and that work is AGPL.

[Dalamud](https://github.com/goatcorp/Dalamud) is AGPL-3.0 as well. An earlier version
of this document called it permissive, which was wrong. It is referenced at build time
and never redistributed from here.

## Why the widget is AGPL

[Umbra](https://github.com/una-xiv/umbra) and its rendering library
[Una.Drawing](https://github.com/una-xiv/drawing) are both licensed
**AGPL-3.0**, in its stock form with no linking exception. An Umbra widget cannot
compile without referencing `Umbra.dll`, `Umbra.Common.dll` and `Una.Drawing.dll`,
and the AGPL grants no permission to combine a covered work with a differently
licensed one except GPLv3.

una-xiv's own `Umbra.SamplePlugin` - the template every widget author is told to
copy - declares `<PackageLicenseExpression>AGPL-3.0-or-later</PackageLicenseExpression>`,
and the third-party widgets in the wild that state a license state the same. So this
is the ecosystem's settled reading, not an interpretation invented here.

## Why the shared files stay MIT

`src/Shared` is `<Compile Include>`-linked into both projects, so its source ends up
inside two AGPL assemblies. MIT permits that direction.

It stays MIT because the IPC gates are meant to be read by anything. Another plugin
that wants the numbers can copy the contract file without taking on the AGPL. That
only holds while the folder references neither KamiToolKit nor Umbra, so keep it to
the base class library.

## What redistribution requires

- **The plugin's zip carries its own license.** `LICENSE.txt` and `NOTICE.txt` are
  packed next to the assemblies. The notice points at the source for this plugin and
  at the exact KamiToolKit commit that was shipped, so it has to be updated together
  with the package version.
- **The source must be available to anyone who receives a binary**, and that goes for
  the plugin and the widget alike. This repository being public satisfies that. If
  you distribute a build anywhere else, point recipients at the source it was
  actually built from - for a modified build, that is yours, not this one.
- **Umbra's own assemblies are never redistributed.** Every reference to them is
  `<Private>false</Private>`, because Umbra forward-references them into its plugin
  load context at runtime. Shipping copies would both break loading and redistribute
  AGPL binaries. Do not change that flag.
