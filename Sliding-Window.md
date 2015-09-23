YATP uses the fixed-size sliding window algorithm to enforce sequential download of pieces needed for continuous video playback in Kodi as shown on the following diagram:

![Sliding window](http://romanvm.github.io/kodi_repo/pictures/sliding-window.png)

This algorithm has proved to be more reliable than libtorrent's built-in sequential download and piece deadlines features.