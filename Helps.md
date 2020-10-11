Welcome to the Youtube-To-MP3-Playlist wiki!

# ffprobe or avprobe not found. Please install one
I know the user asked this for Linux, but I had this issue in Windows (10 64bits) and found little information, so this is how I solved it:

Download LIBAV, I used libav-11.3-win64.7z. Just copy "avprobe.exe" and all DLLs from "/win64/usr/bin" to where "youtube-dl.exe" is.
In case LIBAV does not help, try with FFMPEG, copying the contents of the "bin" folder to where "youtube-dl.exe" is. That did not help me, but others said it did, so it may worth a try.

Hope this helps someone having the issue in Windows.
Source: https://stackoverflow.com/questions/30770155/ffprobe-or-avprobe-not-found-please-install-one