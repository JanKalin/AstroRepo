# Ceiling v1.2 for N.I.N.A. 3.2

`Ceiling` is a N.I.N.A. Advanced Sequencer condition named **Altitude Below Ceiling**
that stops further iterations of a container when the telescope points above a
user-defined Alt/Az ceiling. It is intended for convenience limits such as a balcony roof,
not as a mechanical or personnel-safety interlock.

## New in v1.2: time-to-ceiling estimate

The condition now shows:

- current telescope azimuth and altitude;
- the interpolated ceiling altitude at the current azimuth;
- estimated time remaining to the next ceiling crossing;
- predicted local crossing time;
- predicted crossing azimuth and altitude.

A `Refresh ETA` button recalculates the estimate immediately. The estimate is
also refreshed every time N.I.N.A. evaluates the sequence condition. When a
crossing is predicted, the sequencer displays it in the compact form:

```text
Estimated: Alt 61.0° Az 112.1° at 23:57:31 (in 00:08:42)
```

Prediction method, tracking mode, and coordinate source are retained only in
`DEBUG` logging and are not shown in the sequencer UI.

### Sidereal / King tracking

For ordinary sidereal tracking, v1.2 predicts the future sky path from the
mount-reported:

- right ascension;
- declination;
- local sidereal time;
- site latitude;
- tracking state.

The equatorial-to-horizontal prediction is anchored to the telescope's actual
current Alt/Az. This compensates for small offsets caused by coordinate epoch,
refraction, or driver conventions while retaining the curvature of the real
sky path.

The predicted path is sampled at one-minute intervals. Once the first
below-to-above crossing is bracketed, the crossing time is refined by bisection
to approximately one second.

Default search horizon: **8 hours**. It can be changed in the condition UI
between 0.1 and 24 hours.

### Lunar / Solar / Custom tracking

For tracking modes where fixed RA/Dec is not a suitable model, the plugin uses
a measured-motion fallback after it has two telescope-position samples at
least 20 seconds apart. This extrapolates recent Alt/Az motion and is deliberately
limited to a maximum two-hour prediction horizon because it is an approximation.

N.I.N.A. often calls a loop condition several times within milliseconds. Those
repeated calls are ignored for motion-rate estimation, so they do not corrupt
the measured velocity.

### Tracking stopped or slewing

The ETA is reported as unavailable while the mount is slewing or tracking is
stopped. The actual ceiling condition itself continues to behave exactly as in
v1.1.

## Optional pre-warning

`Pre-warn` is **off by default**.

When enabled, the plugin issues one N.I.N.A. warning when the predicted
crossing enters the configured lead time (10 minutes by default). Repeated
condition evaluations do not produce repeated warnings for the same predicted
crossing.

The warning text is formatted as:

```text
Ceiling (Alt 61.0° Az 112.1°) expected at 23:57:31 (in 00:08:42)
```

The pre-warning does not stop or alter the sequence. The existing ceiling
condition remains responsible for stopping the container once the actual
measured position is above the ceiling.

## Telescope acquisition

The proven v1.1 behavior is preserved:

1. `ITelescopeMediator` is the primary coordinate source.
2. The working UI/reflection telescope discovery remains as a fallback.

The ETA's full sidereal prediction uses `TelescopeInfo` from
`ITelescopeMediator`. If only the reflection fallback is available, the plugin
can still use measured-motion extrapolation after two samples.

## Logging

Routine ceiling checks and ETA calculations are logged at `DEBUG` level.
Actual ceiling crossings remain `WARNING` messages. Optional advance warnings
are logged at `INFO` level.

Example debug output:

```text
CeilingCondition check: Source=ITelescopeMediator, Alt=60.13°, Az=110.77°, Ceiling=61.00°, Points=19, IsAboveCeiling=False
CeilingCondition estimate: ETA=00:08:42, Crossing=2026-09-25 23:57:31, Alt=61.00°, Az=112.14°, Method=sidereal sky-path model, Tracking=Sidereal
```

## Boundary file

At least two distinct azimuth/altitude pairs are required:

```text
# azimuth altitude
0   45
45  48
90  52
180 55
270 50
315 47
360 45
```

Supported separators are whitespace, tab, comma, and semicolon. Lines beginning
with `#`, `//`, or `;` are comments.

Azimuth is normalized to `[0, 360)`. Equivalent `0°` and `360°` entries are
collapsed if they have the same altitude. Conflicting duplicate azimuths are a
validation error.

## Build

Requirements:

- Visual Studio 2022
- .NET 8 SDK
- N.I.N.A. 3.2

The project uses:

```xml
<PackageReference Include="NINA.Plugin" Version="3.2.0.9001" />
<PackageReference Include="System.ComponentModel.Composition" Version="8.0.0" />
```

The known upstream `NU1701` warnings from `ToastNotifications` and
`VVVV.FreeImage` are suppressed specifically with:

```xml
<NoWarn>$(NoWarn);NU1701</NoWarn>
```

A successful Windows build copies `Ceiling.dll` (and the optional PDB) to:

```text
%LOCALAPPDATA%\NINA\Plugins\3.0.0\Ceiling\
```

Close N.I.N.A. before rebuilding if the existing DLL is locked.

## Manual installation of the binary

A pre-built binary is also available: [Ceiling.dll](bin/Release/net8.0-windows7.0/Ceiling.dll). Copy this to 

```text
%LOCALAPPDATA%\NINA\Plugins\3.0.0\Ceiling\
```

restart N.I.N.A. and the plugin should be available.

## Version compatibility

- Assembly version: `1.2.0.0`
- Minimum N.I.N.A. version: `3.2.0.9001`
- Plugin GUID is unchanged from v1.0/v1.1.
- Namespace/type remains `Ceiling.CeilingCondition`, preserving saved-sequence
  compatibility.
