If your imported sound wave is very long and you want to take up as little memory as possible, then you need to compress it.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/compresssoundwave.jpg" alt="An example of compressing the sound wave">
</p>

The compressed sound wave will not be an ImportedSoundWave, but a regular SoundWave object that will contain the audio data you want. It is recommended to leave only "Fill Compressed Buffer" for maximum performance (in this case, the OGG Vorbis buffer will be filled).

**Warning: this feature is currently not supported in UE5!**