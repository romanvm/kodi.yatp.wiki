## Torrents

**Folder for downloading files**

Specifies folder where torrents are downloaded to. If this setting is empty torrents are downloaded to Kodi cache folder.

**Warning!!!** YATP works as a normal torrent-client so it requires full space for downloading streamed files. Make sure that you have enough space on the disk where YATP downloads files to, and connect an external storage (a HDD or a flash drive) if necessary. This especially applies to embedded systems (Raspberry Pi, Android devices etc.) that have limited primary storage. For such systems downloading on an external storage is *strongly recommended*.

**Download speed limit** and **Upload speed limit**

Total download/upload speed limits.

**Enable seeding limits**

Enables ratio and time limits for torrents. This setting requires Kodi restart.

**Seeding ratio limit**

Max. allowed upload/download ratio.

**Keep torrents for**

Max. allowed seeding time (hours).

**Action for expired torrents**

Specifies what to do with expired torrents.

**Delete files for expired torrents**

If the above option is set to "delete", torrents will be deleted along with their downloaded files. **Warning:** Files will be deleted permanently!

##Streaming

**Buffer duration (s)**

At the beginning of video streaming YATP downloads the first piece of a video and tries to determine its duration. If video duration is determined successfully, then the initial buffer size is calculated based on this setting.

**Fallback buffer size (MB)**

If YATP fails to determine video duration, it uses this value as a fallback. For `.ts`/`.m2ts` videos this value is always used because YATP cannot determine duration of those files.

**Sliding window length**

The length of the [[sliding window]] in pieces. Higher values can increase download speed but also increases buffering time.

##Web UI

**Restrict access to web-UI**

Protect YATP [[web-UI]] with login/password. Default login/password: **yatp**/**yatp**.

##Advanced

**YATP sever port**

The port YATP built-in http sever listens to. YATP sever supports [[web-UI]] and [[JSON-RPC]] interfaces, and also serves videofiles to Kodi.

**Torrent client port**

The port used by YATP torrent-client that is based on [libtorrent](http://www.libtorrent.org) library. libtorrent supports automatic port-mapping via UPnP, so usually your network router is configured automatically. If automatic port-mapping fails for some reason, it is recommended to forward this port from your router to the machine on which Kodi runs. Details on manual port-forwarding can be found in the documentation for your network router model.

**libtorrent version**

The version of `libtorrent` library. This setting has a reasonable default value so change it only if you have serious issues with torrent downloading/streaming and if you know what you are doing. Note that your platform might not have a necessary version and in this case the closest available version is used.

**Store persistent torrent data on disk**

Allows to continue torrent seeding after Kodi restart. It is recommended to enable this setting to avoid torrent "hit-and-running", that is downloading torrents without proper seeding.

However, if this setting is enabled, YATP writes torrent resume data on disk every 3 minutes. Torrent resume data are stored in the YATP plugin profile folder. If your Kodi instance runs from a flash disk, this setting may be disabled to reduce flash memory degradation.

**Enable peer encryption**

Encrypt traffic between torrent peers.

**Max. connections**

The max. number of connections libtorrent initiates. For slower systems and/or older router models this setting can be decreased to improve overall system/network performance.

**Timeout before pausing on a missing piece (s)**

If during video streaming YATP stumbles upon a torrent piece that has not been downloaded yet, it waits for this piece for a specified amount of time and then pauses the video being played to continue waiting until the piece is downloaded. Bigger value prevents frequent pausing if a torrent has many "stalled" pieces, but Kodi may abort playback by timeout.
