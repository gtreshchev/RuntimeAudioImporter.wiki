There is a capturable sound wave inherits from the [streaming sound wave](https://github.com/gtreshchev/RuntimeAudioImporter/wiki/Streaming-sound-wave).
It supports capturing audio data from input devices (such as a microphone) so that it can be played back later.

You can use this to capture audio data first and then play sound, or to capture and play sound at the same time simultaneously, without restrictions.
This functionality works just like an imported sound wave, for example, it can be rewound, used in SoundCues, MetaSounds, etc.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/createcapturablesoundwave.jpg" alt="Create Capturable Sound Wave node">
</p>

***

To get all available audio input devices that can be used for capturing, call the corresponding function.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/getavailableinputdevices.jpg" alt="Get Available Audio Input Devices node">
</p>

***

After that, you can start capturing, during which the audio data will be populated from the audio input device, and then stop it when needed.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/getavailableinputdevices.jpg" alt="Get Available Audio Input Devices node">
</p>

***

After that, you can start capturing, during which the audio data will be populated from the audio input device, and then stop it when needed.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/startandstopcapture.jpg" alt="Start and Stop capture nodes">
</p>