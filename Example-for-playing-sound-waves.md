The use of a sound wave in this plugin is slightly different from the regular one.


The main thing you should know is how to rewind a sound wave. When playing a sound wave, **always set "Start Time" to "0"**

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/playsoundzerostarttime.jpg" alt="An example of different methods for playing audio, where Start Time = 0">
</p>

***

To rewind the playback time of the sound wave, use the **Rewind Playback Time** function

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/rewindplaybacktime.jpg" alt="An example of rewinding playback of a sound wave for 32 seconds">
</p>

***

To get the current playing time of the sound wave, use the **Get Playback Time** or **Get Playback Percentage** functions.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/getplayback.jpg" alt="Get Playback Time  and  Get Playback Percentage nodes">
</p>

***

To check if the sound wave is playing, use the **Is Playback Finished** function.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/isplaybackfinished.jpg" alt="Is Playback Finished node">
</p>

***

To track the end of audio playback, bind to the **On Audio Playback Finished** delegate.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindeventonaudioplaybackfinished.jpg" alt="An example of binding to the "On Audio Playback Finished" delegate">
</p>

***

You can manually clear the audio data using the **Release Memory** function. It is not recommended to do manually, but it can be useful if you have disabled Garbage Collector.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/releasememory.jpg" alt="Release Memory node">
</p>