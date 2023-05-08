Once you have imported a sound wave, you can export it to memory or a file in one of the supported formats: `OGG VORBIS`, `WAV`, `BINK`, `RAW (PCM)`. You can also override the sample rate (i.e., resample) and number of channels (i.e., mix) if needed.

Note: Exporting to `BINK` format is only supported on UE5 on Windows x64, Mac, and Linux.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/exportsoundwave.jpg" alt="Export Sound Wave nodes">
</p>

***

You can transcode one RAW format into another using the corresponding functions.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/transcoderaw.jpg" alt="Transcode RAW Data nodes">
</p>

***

To obtain basic audio header information (metadata) from audio data, consider using the following functions as they are more cost-effective than the full process of importing the audio into a sound wave.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/getaudioheaderinfo.jpg" alt="Get Audio Header Info nodes">
</p>

***

To manually determine the audio data format, you have two options. The first is based on file extension recognition, while the second method involves analyzing the audio data, which is more accurate but requires loading the audio data into memory. Note that the process is automatically performed during the import stage, so manual intervention is not necessary.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/getaudioformat.jpg" alt="Get Audio Format nodes">
</p>

***

You can use the **OnGeneratePCMData** delegate to obtain PCM data as the sound wave plays. This is useful when processing or analyzing the PCM audio data.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/ongeneratepcmdata.jpg" alt="On Generate PCM Data delegate">
</p>

***

The **OnPopulateAudioData** delegate can be used to obtain newly populated PCM data, which is particularly useful for streaming sound waves and can simplify the audio analysis process.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/onpopulateaudiodata.jpg" alt="On Populate Audio Data delegate">
</p>

***

You can scan a directory, with the option to search recursively, for audio files. The resulting string array will contain the paths of the audio files, which can be imported.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/scandirectoryforaudiofiles.jpg" alt="Scan Directory For Audio Files">
</p>

***

This function can convert seconds (e.g., playback time) into either the **hh:mm:ss** or **mm:ss** format string, depending on the length.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/convertsecondstostring.jpg" alt="Convert Seconds To String node">
</p>