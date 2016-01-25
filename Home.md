# Yet Anoter Torrent Player

Yet Anoter Torrent Player (YATP) is a torrent streaming video plugin for [Kodi](http://kodi.tv) mediacenter.
It allows to watch video torrents in Kodi while downloading them in the background. The plugin can also be used as a simple torrent-client.

YATP uses special [[sliding window]] and [[controlled file serving]] algorithms to ensure uninterrupted video playback in Kodi. These algorithms also allow a user to jump/seed to any part of a video - after a short pause needed to download necessary pieces from the torrent playback will continue from a new position (it may not work with some torrents).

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

**Supported with issues**: Android ARMv7/x86. In Kodi for Android importing binary Python modules is seriously broken. Permission issues for binary libraries on Android worsen the situation even more. YATP uses a "magic" workaround developed by guys from the [unofficial Russian Kodi forum](http://xbmc.ru), but this workaround may not work on some Android devices. **There's nothing I can do here**. If YATP server fails to start and Kodi log contains the message: "Your platform is not supported" then, alas, you are out of luck.

YATP uses binary compiled [libtorrent](http://libtorrent.org) Python bindings (v. 0.16.19) for the platforms listed above. If you can compile statically linked Python bindings for libtorrent 0.16.19 for other platforms and share those compiled modules with me, I will gladly add support for those platforms in YATP.

##Configuring YATP

YATP is configured using [[Plugin Settings]] dialog in Kodi. Make sure that you have set all necessary options before using YATP, especially **Folder for downloading files**.

Initially all options are set to reasonable default values. Don't change option values if you don't know what they are for.