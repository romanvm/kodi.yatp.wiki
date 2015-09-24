YATP uses the fixed-size sliding window algorithm to enforce sequential download of pieces needed for continuous video playback in Kodi as shown on the following diagram:

![Sliding window](http://romanvm.github.io/kodi_repo/pictures/sliding-window.png)

At the beginning of the streaming process all pieces in a videofile receive 0 download priority. Then the 1st piece in the sliding window receives max. priority and the other pieces in the window receive normal priority, i.e. YATP starts downloading pieces within the window. As soon as the 1st piece is downloaded, the 2nd piece receives max. priority and 1 more piece with normal priority is added to the end of the window, i.e. the window moves (slides) forward by one piece. The process continues until the start of the sliding window reaches the end of the videofile.

This algorithm has proved to be more reliable than libtorrent's built-in sequential download and piece deadlines features.