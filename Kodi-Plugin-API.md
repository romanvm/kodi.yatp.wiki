Kodi plugin API allows to start torrent streaming from other Kodi video plugins or from .STRM files using special `plugin://` URLs with additional parameters.

The following plugin calls are supported.
***
**1.**
```
plugin://plugin.video.yatp/?action=play&torrent=<url-encoded path to a .torrent file or a magnet link>
```
This call will add a torrent to the libtorrent session and start playing the biggest video file. Such call is optimal for "one title" torrents that contain one main videofile and (optionally) smaller sample file(s).

YATP accepts local paths and remote URLs for .torrent files, and magnet links. **Warning**: paths on network filesystems (smb/nfs) are not supported!

***
**2.**
```
plugin://plugin.video.yatp/?action=play&torrent=<url-encoded path to a .torrent file or a magnet link>&file_index=<N>
```
This call will add a torrent to the libtorrent session and start playing the N-th videofile in the torrent. The file index **N** must be valid, otherwise **IndexError** exception will be raised. Note that YATP counts only videofiles. If a torrent includes files of other types, they are ignored.
***
**3.**
```
plugin://plugin.video.yatp/?action=play&torrent=<url-encoded path to a .torrent file or a magnet link>&file_index=dialog
```
This call will add a torrent to the libtorrent session and, if the torrent contains more than one videofile, show a selection dialog allowing to choose a file for playing. This call is better be used in .STRM files, containing playback links for multi-file torrents. This is because if a .STRM file contains a `plugin://` call URL, Kodi expects this URL to be resolved to a playable link.
***
**4.**
```
plugin://plugin.video.yatp/?action=list_files&torrent=<url-encoded path to a .torrent file or a magnet link>
```
This call will add a torrent to the libtorrent session and then display a list of videofiles as a Kodi virtual folder. Then you can select individual files to play.
***
**5.**
```
plugin://plugin.video.yatp/?action=play_file&info_hash=<torrent info-hash>&file_index=<N>
```
This call will start to play the N-th videofile in a torrent that has been previously added via `add_torrent` [[JSON-RPC]] call. The file index **N** must be valid, otherwise **IndexError** exception will be raised.

**WARNING**: you **must** add a torrent to YATP (e.g. with `add_torrent` JSON-RPC method) before using this call, otherwise results will be unpredictable.

Note: technically, `info_hash` parameter is not necessary here as it is not used in the code processing this URL, but it is strongly recommended to use unique playback links in Kodi, so torrent info-hash can be used as such unique ID.