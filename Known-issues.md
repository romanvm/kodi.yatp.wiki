* YATP fails to start on Windows systems if the current username contains non-ASCII characters (e.g. Russian). In this case use portable installation (start `kodi.exe` with `-p` parameter) from a folder that has only ASCII characters in its name.

* Initial buffering sometimes takes too long. Please be patient. YATP starts playback as soon as all necessary pieces from a video file are downloaded.

* Video jump/seek may not work on torrents with large piece size (>1-2MB). Such "big-piece" torrents are badly suited for streaming in general, so other issues may occur too. There's nothing can be done here because when it takes too long to download each of those large pieces because of their sheer size, such situation can hardly be called "streaming".

* YATP shows incorrect download % value (close to 99%) for torrents that are being streamed. This is normal behavior.

* [SPMC](http://spmc.semperpax.com/) is not supported because it requires its own compiled `libtorrent` library that is not available at this moment. It's completely up to [[script.module.libtorrent]] maintainers **if** (and when) this library will be built. 