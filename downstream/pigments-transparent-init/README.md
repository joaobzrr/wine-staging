# Pigments transparent initial surface

This downstream patch fixes the short opaque-white frame that appears when a
layered JUCE window (Arturia Pigments menus, shadows and tooltips) is first
presented.

## Provenance

| Item | Value |
|---|---|
| Upstream Wine base | `wine-11.23` = `6a4bd25bb98dd0a840bef4a5ee8e8f4e07f3a987` |
| Wine-Staging release | `v11.23` = `9fbb624cd3dccb18237d7069a3ddb638aadaaa73` |
| Staging patchset | `staging/upstream-commit` = `6a4bd25bb98dd0a840bef4a5ee8e8f4e07f3a987` |
| Downstream patch | `0001-win32u-transparent-initial-surface.patch` |
| Patch SHA-256 | `4bd5742a7370e1fd118bf33127f903d7794da2a048173e666d2fd0e20dabc81d` |

WO0103/WO0104 wrote and validated the patch. It changes
`window_surface_create()` to take a `BOOL transparent` argument and initialise
alpha-capable surfaces with `0x00` instead of `0xff`. Opaque surfaces keep the
existing `0xff` initialisation.

## Apply

After the Wine-Staging patchset, from the Wine source root:

```sh
patch -p1 < downstream/pigments-transparent-init/0001-win32u-transparent-initial-surface.patch
```

## Build scope

Only the affected Unix libraries need rebuilding:

```text
dlls/win32u/win32u.so
dlls/winex11.drv/winex11.so
```

A full Wine-Staging runtime additionally requires the PE build. See
`downstream/BUILD.md`.

## Status

Experimental, downstream-only. Not submitted upstream. Runtime adoption is a
separate decision.
