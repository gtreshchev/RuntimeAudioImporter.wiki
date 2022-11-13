A streaming sound wave is a wave that supports the dynamic adding of audio data, including during playback.

The idea is quite simple, create a streaming sound wave and populate the audio data dynamically.

First you need to create a streaming sound wave.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/createstreamingsoundwave.jpg" alt="Create Streaming Sound Wave node">
</p>

***

You can then play back that sound wave. However, this is not necessary to do now, you can start playing the sound wave later.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/playsoundwave.jpg" alt="Various examples of playing a sound wave">
</p>

***

After that, you can call the appropriate functions to dynamically append audio data to the end of the existing buffer. Playback will follow the sequence of these appends.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/appendaudiodata.jpg" alt="Various examples of appending audio data">
</p>

***

For memory optimization purposes, you can also release already played audio data, which is relevant if your playback should not be rewound. Don't call this function too often as it will reallocate memory for all audio data.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/releaseplayedaudiodata.jpg" alt="Release Played Audio Data node">
</p>