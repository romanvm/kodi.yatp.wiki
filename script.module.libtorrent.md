# script.module.libtorrent

The `script.module.libtorrent` addon is a collection of binary [libtorrent](http://www.libtorrent.org/python_binding.html) libraries (extension modules) for Python 2.x. This collection is compiled by guys from [the unofficial Russian Kodi forum](http://xbmc.ru/forum/showthread.php?t=4728) and includes `libtorrent` modules for most of the hardware/software platforms that can run Kodi. YATP uses this addon as an external dependency, and `script.module.libtorrent` should be installed automatically when you install YATP from my repository.

For most platforms several versions of `libtorrent` are available. YATP allows to select a `libtorrent` version on "Advanced" tab of the plugin settings dialog. If the selected version is not available on a specific platform, the closest available version is used.

**Note**: The "libtorrent version" option has a reasonable default value and should be changed only if you experience serious problems with your YATP installation. Do not touch this option if you don't know what you are doing!