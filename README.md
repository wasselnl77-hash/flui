# flui

The toolkit behind the FreeLFS desktop: windows, text, icons and widgets for Wayland, in plain C.

Part of [FreeLFS](https://github.com/wasselnl77-hash/freelfs), an independent Linux distribution that ended in December 2026. This repository holds the code on its own,
with its history, for anyone who wants to use it or carry it on. The copy in the FreeLFS repository stays as it was in the last release.

## What is in here

| Folder | What |
|---|---|
| `flui` | the library |
| `drawtest` | a drawing test for the graphics stack |

## Build

Needs:

- wayland-client, wayland-protocols, freetype2, harfbuzz, fontconfig, xkbcommon, libpng (and gbm for drawtest)

```sh
cd flui
make
sudo make install PREFIX=/usr LIBDIR=/usr/lib64
```

Builds in a clean Fedora 45 container. (Tested 2026-12-20.)

Most folders have their own README.

## State

Nobody maintains this full time. Issues and pull requests are welcome; if you want to take it over, open an issue.

## License

Apache License 2.0. Keep the [NOTICE](NOTICE) file if you redistribute it.
