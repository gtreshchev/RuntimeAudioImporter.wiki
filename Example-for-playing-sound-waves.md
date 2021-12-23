The use of a sound wave in this plugin is slightly different from the regular one.

The main thing you should know is how to rewind a sound wave. When playing a sound wave, **always set "Start Time" to "0"**. To rewind, use the "Rewind Playback Time" function (it can be called even before the sound wave is played).

![An example of different methods for playing audio, where Start Time = 0](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/playsoundzerostarttime.jpg)


To rewind the playback time of the sound wave, use the **Rewind Playback Time** function

![An example of rewinding playback of a sound wave for 32 seconds](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/rewindplaybacktime.jpg)


To get the current playing time of the sound wave, use the **Get Playback Time** or **Get Playback Percentage** functions.

![Get Playback Time  and  Get Playback Percentage nodes](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/getplayback.jpg)


To check if the sound wave is playing, use the **Is Playback Finished** function.

![Is Playback Finished node](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/isplaybackfinished.jpg)


To track the end of audio playback, bind to the "On Audio Playback Finished" delegate.

![An example of binding to the "On Audio Playback Finished" delegate](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindeventonaudioplaybackfinished.jpg)


You can manually clear the audio data using the **Release Memory** function. It is not recommended to do manually, but it can be useful if you have disabled Garbage Collector.

![Release Memory node](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/releasememory.jpg)