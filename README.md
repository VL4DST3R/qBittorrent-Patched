qBittorrent - A BitTorrent client in Qt
------------------------------------------

### About this fork
This is a custom build of qBittorrent with the following change:

**Sequential download and first/last piece priority are enabled by default** for all newly added torrents.

In the official release, the "Sequential download" and "First/last piece priority" checkboxes in the Add New Torrent dialog are unchecked by default. This fork changes both to checked by default, restoring the behavior from older qBittorrent versions.

**Why?**
- Sequential download downloads pieces in order (1st, 2nd, 3rd...) instead of rarest-first
- First/last piece priority ensures the beginning of the file downloads first
- Together, these enable smooth media playback directly from torrents without waiting for the full file

**How it works:**
A single patch modifies `src/base/bittorrent/addtorrentparams.h`, changing the default values of `sequential` and `firstLastPiecePriority` from `false` to `true`. This is a 2-line change - no UI modifications required.

> Practical answer to [qbittorrent/qBittorrent#164](https://github.com/qbittorrent/qBittorrent/issues/164#issuecomment-7623821322) - As someone put it: *"Give people what they want."* It was first requested in ~2012 and is still unresolved as of me writing this. If this ever gets adopted officially, "closes" the #164 saga. (It won't.) Until then, you're welcome.

[![Build Status](https://github.com/VL4DST3R/qBittorrent-Patched/actions/workflows/build_patched.yml/badge.svg)](https://github.com/VL4DST3R/qBittorrent-Patched/actions)
********************************
### Original Description:
qBittorrent is a bittorrent client programmed in C++ / Qt that uses
libtorrent (sometimes called libtorrent-rasterbar) by Arvid Norberg.

It aims to be a good alternative to all other bittorrent clients
out there. qBittorrent is fast, stable and provides unicode
support as well as many features.

The free [IP to Country Lite database](https://db-ip.com/db/download/ip-to-country-lite) by [DB-IP](https://db-ip.com/) is used for resolving the countries of peers. The database is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

### Installation:

Refer to the [INSTALL](INSTALL) file.

### Public key:
Starting from v3.3.4 all source tarballs and binaries are signed.<br />
The key currently used is 4096R/[5B7CC9A2](https://pgp.mit.edu/pks/lookup?op=get&search=0x6E4A2D025B7CC9A2) with fingerprint `D8F3DA77AAC6741053599C136E4A2D025B7CC9A2`.<br />
You can also download it from [here](https://github.com/qbittorrent/qBittorrent/raw/master/5B7CC9A2.asc).<br />
**PREVIOUSLY** the following key was used to sign the v3.3.4 source tarballs and v3.3.4 Windows installer **only**: 4096R/[520EC6F6](https://pgp.mit.edu/pks/lookup?op=get&search=0xA1ACCAE4520EC6F6) with fingerprint `F4A5FD201B117B1C2AB590E2A1ACCAE4520EC6F6`.<br />

### Misc:
For more information please visit:
https://www.qbittorrent.org

or our wiki here:
https://wiki.qbittorrent.org

Use the forum for troubleshooting before reporting bugs:
https://forum.qbittorrent.org

Please report any bug (or feature request) to:
https://bugs.qbittorrent.org

Official IRC channel:
[#qbittorrent on irc.libera.chat](ircs://irc.libera.chat:6697/qbittorrent)

------------------------------------------
sledgehammer999 \<sledgehammer999@qbittorrent.org\>
