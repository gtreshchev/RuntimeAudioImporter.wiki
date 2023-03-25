To play back an imported sound wave, use the same functions as for a regular one. For example using the PlaySound2D or Play function from an audio component such as Sound Cue.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/playsoundwave.jpg" alt="Various examples of playing a sound wave">
</p>

***

To rewind the playback time of the sound wave, use the **Rewind Playback Time** function.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/rewindplaybacktime.jpg" alt="An example of rewinding playback of a sound wave for 32 seconds">
</p>

Note: when audio data has been trimmed from the beginning (eg. using the ReleasePlayedAudioData function), the playback time is determined by the DurationOffset property.

Additionally, in UE versions up to 4.27, if you want to start playback from a specific time greater than 0, you must use this function instead, beforehand. Otherwise, the sound may not play back properly due to internal engine issues handling the procedural waves. This has been fixed in the engine since version 5.0.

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

***

For memory optimization purposes, you can also release already played audio data, which is relevant if your playback should not be rewound back. Don't call this function too often as it will reallocate memory for all audio data.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/releaseplayedaudiodata.jpg" alt="Release Played Audio Data node">
</p>

Note: when calling this function, to rewind playback time to the beginning and not get confused with timing, use the **DurationOffset** property (which defines the amount of audio data released to properly handle continuous playback).

***

To change the sample rate (i.e., resample) or number of channels (i.e., mix) in the imported sound wave, you can call the appropriate functions. This will modify the entire sound wave data and affect the output from the `OnGeneratePCMData` and `OnPopulateAudioData` delegates accordingly.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/resampleandmix.jpg" alt="Resample Sound Wave and Mix Sound Wave Channels nodes">
</p>