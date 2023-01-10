A streaming sound wave is a wave that supports the dynamic adding of audio data, including during playback. It has the same functionalities as the imported sound wave, for example, it can be rewound, used in SoundCues, MetaSounds, etc.

First you should create a streaming sound wave.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/createstreamingsoundwave.jpg" alt="Create Streaming Sound Wave node">
</p>

***

You can then play back that sound wave. However, this is not necessary to do now, you can start playing the sound wave later.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/playsoundwave.jpg" alt="Various examples of playing a sound wave">
</p>

***

You can optionally pre-allocate audio data (bytes) to avoid reallocating the entire PCM buffer each time the audio data is appended.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/preallocateaudiodata.jpg" alt="Pre Allocate Audio Data">
</p>

***

After that, you can call the appropriate functions to dynamically append audio data to the end of the existing buffer. Playback will follow the sequence of these appends.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/appendaudiodata.jpg" alt="Various examples of appending audio data">
</p>

***

In the end, your implementation might look like this.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/streamingsoundwave.jpg" alt="An example of using a streaming sound wave">
</p>