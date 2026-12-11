# Building the downstream Wine-Staging runtime

## Source inputs

```text
Wine             https://github.com/wine-mirror/wine  tag wine-11.23
Wine-Staging     https://github.com/wine-staging/wine-staging  tag v11.23
Downstream fix   downstream/pigments-transparent-init/
```

Wine-Staging `v11.23` is based on exactly upstream `wine-11.23`
(`6a4bd25bb98dd0a840bef4a5ee8e8f4e07f3a987`).

## Apply the patchset

```sh
cd wine-11.23
/path/to/wine-staging/staging/patchinstall.py --all
patch -p1 < /path/to/wine-staging/downstream/pigments-transparent-init/0001-win32u-transparent-initial-surface.patch
```

## Native-only Unix libraries (no PE toolchain)

```sh
./configure --enable-win64 --without-mingw --without-wayland --disable-tests
make -j"$(nproc)" dlls/win32u/win32u.so dlls/winex11.drv/winex11.so
```

This is sufficient to rebuild and test the two libraries that carry the fix.
It does not produce PE modules or a complete runtime.

## Full runtime

A complete Wine-Staging runtime also needs the PE build. That requires either
MinGW-w64 (`x86_64-w64-mingw32-gcc`, `dlltool`, `ld`) or a clang/lld PE
toolchain (`clang`, `llvm-dlltool`, `lld-link`). Neither was present or
authorized during WO0106.

## Reproducibility

Record the Wine tag commit, the Wine-Staging tag commit, the downstream patch
SHA-256, the configure arguments and the resulting `win32u.so`/`winex11.so`
hashes. Never commit build outputs.
