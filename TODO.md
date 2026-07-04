# qBittorrent-Patched Fork - TODO

## UI Checkboxes for Sequential Settings

### Background
- PR #14338 (Feb 2021) added CLI flags `--sequential` and `--first-and-last` but NO UI checkboxes
- There are NO settings in Options → Advanced for these defaults in any version
- The maintainers consider sequential downloading "peer ruinous" and actively resisted UI implementation
- Our 2-line patch (changing `addtorrentparams.h` defaults to `true`) is the only way to enable these by default
- Adding UI checkboxes would require patching 4-5 files (~60-80 lines) instead of 2

### Files to Patch (relative to qBittorrent source)

1. **`src/base/preferences.h`**
   - Add two new boolean settings: `sequentialDefault` and `firstAndLastDefault`
   - Add getter/setter methods for both

2. **`src/base/preferences.cpp`**
   - Initialize defaults to `true` (our fork's behavior)
   - Wire up save/load to config file

3. **`src/gui/advancedsettings.cpp`**
   - Add two checkboxes to the Advanced settings dialog UI
   - Wire up save/load logic to persist checkbox state
   - Location: BitTorrent section of the Advanced settings widget

4. **`src/gui/addnewtorrentdialog.cpp`**
   - Read from preferences instead of hardcoded `false`
   - Set checkbox state from preferences on dialog open
   - Save checkbox state to preferences on dialog close

5. **`src/base/bittorrent/addtorrentparams.h`**
   - Change defaults from `false` to `true` (existing patch)
   - Or make defaults read from preferences if UI is implemented

### Implementation Notes
- Advanced settings dialog uses a table layout with column headers "Setting" and "Value"
- Each setting is a row with a label and an editable control
- Save/load uses `Preferences::instance()` singleton
- Settings persist in `%APPDATA%\qBittorrent\qBittorrent.ini` under `[Preferences]` section
- Must call `saveAdvancedSettings()` to persist changes

### Testing Checklist
- [ ] Patch applies cleanly to latest upstream release
- [ ] UI checkboxes appear in Advanced settings
- [ ] Checkboxes persist across restarts
- [ ] New torrents use checkbox state as defaults
- [ ] Existing torrents unaffected
- [ ] Workflow builds successfully with all patches

### Related Links
- PR #14338: https://github.com/qbittorrent/qBittorrent/pull/14338
- Issue #164: https://github.com/qbittorrent/qBittorrent/issues/164
- Issue #9746: https://github.com/qbittorrent/qBittorrent/issues/9746
- Current patch: `sequential-defaults.patch` (2 lines, `addtorrentparams.h`)
