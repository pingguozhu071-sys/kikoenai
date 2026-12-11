# Changelog

## 0.6.1 — 2026-12-11

### Changed

- Relicensed the current source and future releases under the MIT License. Previously published releases, including `0.6.0`, remain under the license shipped with those releases.
- No functional changes since 0.6.0.

## 0.6.0 — 2026-12-09

### Added

- Folder-scoped downloads: each folder row can queue its entire subtree, so bonus tracks, scripts or no-SFX versions can be downloaded without the rest of the work.
- Download type filters: all files / audio / MP3 / scripts and subtitles / images.
- Clickable circle and voice-actor names on the work detail page, opening the corresponding namespaced search.
- Share menu on the work detail page: copy the source-site link or the DLsite product link.
- Native right-click menu in text fields (undo, redo, cut, copy, paste, select all) and copy for selected text.
- Built-in public-server presets and a one-step “Save & restart” action in Settings.
- Playlist picker in the work detail page now lists every playlist, with file counts and privacy levels.

### Fixed

- Playlist creation rejected by the server because the privacy field was sent as a string instead of the numeric enum.
- Playlist deletion sent the wrong field name and failed with a validation error.
- Playlist lists were capped at the server’s default page size, so newly created playlists could disappear.
- Restarting after a server change could reload the previous address because the old value leaked into the child process environment.
- Startup could hang while probing proxies if the saved proxy was unreachable.
- Home recommendation rows no longer block each other or spin forever when the recommendation service is unavailable; cached rows and stable fallbacks are used.

### Changed

- Lyric window styles are now **Classic** and **Liquid Glass**; the Frosted style was removed.
- Desktop lyric glass uses screen sampling and a hardened chroma-corruption guard. Windows Acrylic and Mica were evaluated and removed: in this frameless always-on-top form they turn solid grey when the window loses focus.
- Downloads share one queue helper for whole-work, folder-scoped and type-filtered downloads.
