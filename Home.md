# Yet Anoter Torrent Player

Yet Anoter Torrent Player (YATP) is a torrent streaming video plugin for [Kodi](http://kodi.tv) mediacenter.
It allows to watch video torrents in Kodi while downloading them in the background. The plugin can also be used as a simple torrent-client.

YATP uses special [[sliding window]] and [[controlled file serving]] algorithms to ensure uninterrupted video playback in Kodi. These algorithms also allow a user to jump/seek to any part of a video - after a short pause needed to download necessary pieces playback will continue from a new position (it may not work with some torrents).

**Main features:**

- Video torrents playback in Kodi (avi, mkv, mp4, mov, ts, m2ts files).
- Seeding after playback.
- Speed, ratio and time limits for torrents.
- Support for multi-file torrents - you can select individual video files for playback.
- Support for magnet links, local and remote .torrent files.
- Support for jump/seek to arbitrary parts of the video.
- Web-UI for managing torrents.
- Rich API for integration with other torrent plugins for Kodi.

##Supported platforms
**Supported**: Windows, Linux x86-32/x86-64/ARMv6/ARMv7 (including OpenELEC), OS X x86-64. On those platforms YATP should work without problems.

**Supported with issues**: Android ARMv7/x86. In Kodi for Android importing binary Python modules is seriously broken. Permission issues for binary libraries on Android worsen the situation even more. YATP uses a "magic" workaround developed by guys from the [unofficial Russian Kodi forum](http://xbmc.ru), but this workaround may not work on some Android devices. **There's nothing I can do here**.

**Experimental support (untested)**: iOS. The newest [[script.module.libtorrent]] release includes python-libtorrent 1.0.9 binaries for iOS platform, so YATP may work on those devices too.

YATP uses [[script.module.libtorrent]] library addon that provides a collection of binary compiled
[libtorrent](http://www.libtorrent.org/) Python modules for various hardware/software platforms.
