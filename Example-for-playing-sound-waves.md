The use of a sound wave in this plugin is slightly different from the regular one.

The main thing you should know is how to rewind a sound wave. When playing a sound wave, **always set "Start Time" to "0"**. To rewind, use the "Rewind Playback Time" function (it can be called even before the sound wave is played).

To get the current playing time of the sound wave, use the "Get Playback Time" or "Get Playback Percentage" functions.

To check if the sound wave is playing, use the "Is Playback Finished" function.

To track the end of audio playback, bind to the "On Audio Playback Finished" delegate.

You can manually clear the audio data using the "Release Memory" function. It is not recommended to do manually, but it can be useful if you have disabled Garbage Collector.