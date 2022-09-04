### Warning! It has garbage collection issues, so it's not recommended to use it.

If your imported sound wave is very long and you want to take up as little memory as possible, then you need to compress it. However, note that garbage collection and stability issues are possible.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/compresssoundwave.jpg" alt="An example of compressing the sound wave">
</p>

The compressed sound wave will not be an ImportedSoundWave, but a regular SoundWave object that will contain the compressed OGG Vorbis audio data. It is recommended to leave only "Fill Compressed Buffer" for maximum performance.