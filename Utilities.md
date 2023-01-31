After you have imported a sound wave, you can export it to memory or a file. The supported formats for exporting are the following: OGG VORBIS, WAV, and RAW (PCM).

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/exportsoundwave.jpg" alt="Export Sound Wave nodes">
</p>

***

You can transcode one RAW format to another using the corresponding functions.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/transcoderaw.jpg" alt="Transcode RAW Data nodes">
</p>

***

You can manually try to get the audio data format. The first method involves recognition by file extension. The second involves recognition from audio data, which is more accurate, but expensive, as it involves loading audio data into memory. This does not need to be called manually as it is called automatically when importing.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/getaudioformat.jpg" alt="Get Audio Format nodes">
</p>

***

You can bind to the **On Generate PCM Data** delegate to get PCM data as the sound wave plays. This can be useful when analyzing audio data.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/ongeneratepcmdata.jpg" alt="On Generate PCM Data delegate">
</p>

***

You can convert seconds (e.g. playback time) to **hh:mm:ss** or **mm:ss** format string depending on the length using this function.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/convertsecondstostring.jpg" alt="Convert Seconds To String node">
</p>