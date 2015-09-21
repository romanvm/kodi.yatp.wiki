YATP uses JSON-RPC protocol for more granular control over torrent operations. YATP's implementation of JSON-RPC is compliant with JSON-RPC 2.0 standard, though `jsonrpc` and `id` properties are ignored in incoming requests.

The current list of supported methods with brief descriptions is available via YATP's web-UI at the following address:
```
http://<Kodi hostname or IP>:8668/json-rpc
```
The methods are executed via the same address using `POST` http-requests. A `POST` request with a JSON-RPC method must contain  `Content-Type: application/json` header.

If you want to have full control over torrent streaming operations, with JSON-RPC you can implement your own client for YATP in your torrent plugin for Kodi. The basic workflow for streaming a videofile from a torrent is the following:

1. Send a torrent to YATP usign `add_torrent` method. YATP accepts local and remote (http/https) paths to .torrent files and magnet links. **Warning**: paths on networked filesystems (smb/nfs) are not supported!
2. Periodically check if the torrent has been added to YATP using `check_torrent_added` method. Usually, .torrent files are added almost instantaneously, but processing magnet links takes some time.
3. As soon as `check_torrent_added` returns `true`, get added torrent data using `get_last_added_torrent` method. This method will return a JSON object containing a torrent`s info-hash as a string (technically, this is an info-hash hexdigest) and the list of files in the torrent along with their sizes. The info-hash is used as a primary torrent ID for other JSON-RPC methods.
4. Select a videofile from the torrent one way or another and send its index to YATP using `buffer_file` method.
5. Check buffering status using `check_buffering_complete` method. You can also get buffering progress via `get_buffer_percent` method to show some feedback to a plugin user.
6. As soon as `check_buffering_complete` returns `true`, construct a playable URL by combining a Kodi machine hostname or IP, the YATP server port number (`8668` by default), `/stream` sub-path, and a URL-quoted relative path to the videofile obtained from `get_last_added_torrent` method, and then pass this URL for Kodi to play. For example, if a relative path to a videofile is `foo/bar baz.avi` then the full playable URL will be:
```
http://<Kodi hostname or IP>:8668/stream/foo/bar%20baz.avi
```
Note that a space in the filename is replaced with `%20`, i.e. the the filename is URL-quoted.