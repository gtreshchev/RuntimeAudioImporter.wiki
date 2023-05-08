**WARNING: This documentation will only be relevant for UE >= 5.3 with [this](https://github.com/EpicGames/UnrealEngine/pull/9885) and [this](https://github.com/EpicGames/UnrealEngine/pull/9901) PRs that are not merged yet.**

**And due to scaling issues that are not resolved in MetaSounds yet, only imported sound wave is supported, without its derived waves (e.g. streaming and capturable sound waves are not supported).**

Imported sound wave can be used in MetaSounds to play with Wave Player, just like a regular sound wave. Though there are some extra steps to make this support.

***

First, you should enable the MetaSound plugin for your project.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/enablemetasoundplugin.jpg" alt="Enable MetaSound plugin">
</p>

***

After that, go to the RuntimeAudioImporter [MetaSounds git branch](https://github.com/gtreshchev/RuntimeAudioImporter/tree/metasounds) and grab the plugin from there [(direct download link)](https://github.com/gtreshchev/RuntimeAudioImporter/archive/refs/heads/metasounds.zip), which adds all the dependencies to support MetaSounds.

***

In the MetaSounds editor, create a new `Imported Wave` input, which should be converted to a `Wave Asset` type using the following node.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importedwavetowaveassetnode.jpg" alt="Imported Wave To Wave Asset node">
</p>

***

Afterwards you can use all the same functionalities that are supposed to be on the `Wave Asset` type, e.g. play it using the wave player node as follows.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/metasoundplaybackexample.jpg" alt="MetaSound playback example">
</p>

***

The workflow for importing audio data is the same, but after your sound wave is ready, you must also call the appropriate function to prepare the sound wave for use by MetaSounds.

Note: if you use [Streaming](https://github.com/gtreshchev/RuntimeAudioImporter/wiki/Streaming-sound-wave) (including [Capturable](https://github.com/gtreshchev/RuntimeAudioImporter/wiki/Capturable-sound-wave)) sound wave, you should prepare the sound wave each time you append audio data so that you always have the latest audio data loaded into MetaSounds. Don't call this too often, as it's quite a resource-intensive operation.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/preparesoundwaveformetasound.jpg" alt="Prepare Sound Wave For MetaSounds">
</p>

***

You can then set the wave parameter for your MetaSound's audio component and play it back as needed.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/setwaveparameter.jpg" alt="Set Wave Parameter node">
</p>

***

In the end, your implementation might look like this.

Blueprints:

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importaudioformetasounds.jpg" alt="Import audio for MetaSounds example">
</p>

MetaSounds:

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/playaudioinmetasounds.jpg" alt="Play audio in MetaSounds example">
</p>