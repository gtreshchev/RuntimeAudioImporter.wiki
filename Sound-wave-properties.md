You can directly retrieve the entire PCM buffer from a sound wave.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/getpcmbuffer.jpg" alt="Get PCM Buffer node">
</p>

***

You can set looping to automatically rewind the sound wave playback time to zero and play after playback ends.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/setlooping.jpg" alt="Set Looping node">
</p>

***

You can set the volume of the sound being played.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/setvolume.jpg" alt="Set Volume node">
</p>

***

You can set the pitch of the sound being played.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/setpitch.jpg" alt="Set Pitch node">
</p>

***

You can set subtitles, namely, define the text and the time at which they should be displayed.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/setsubtitles.jpg" alt="Set Looping node">
</p>

***

To change the sample rate (i.e., resample) or number of channels (i.e., mix) in the imported sound wave, you can call the appropriate functions. This will modify the entire sound wave data and affect the output from the `OnGeneratePCMData` and `OnPopulateAudioData` delegates accordingly.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/resampleandmix.jpg" alt="Resample Sound Wave and Mix Sound Wave Channels nodes">
</p>