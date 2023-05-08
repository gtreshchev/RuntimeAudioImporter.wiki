There is a capturable sound wave derived from the [streaming sound wave](https://github.com/gtreshchev/RuntimeAudioImporter/wiki/Streaming-sound-wave).
It supports capturing audio data from input devices (such as a microphone) so that it can be played back later.

It provides the same capabilities as an imported sound wave, including rewinding, usage in SoundCues, MetaSounds, and more. With this feature, you can choose to capture audio data first and play it later, or capture and play audio simultaneously, without limitations.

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
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/startandstopcapture.jpg" alt="Start and Stop capture nodes">
</p>

***

You can optionally mute or unmute sound capture to prevent the accumulation of audio data without interrupting the capturing process. Sometimes it is useful when switching capturing frequently, because when you start recording through StartCapture, there are minor hitches on the engine's side.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/togglemute.jpg" alt="Toggle Mute nodes">
</p>

***

In the end, your implementation might look like this.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/capturablesoundwave.jpg" alt="An example of using a capturable sound wave">
</p>

<details>
<summary>Troubleshooting</summary>
<br>For audio capturing to work on Android, you must request the <b>android.permission.RECORD_AUDIO</b> permission. Starting with Android 5.0 (Lollipop), this permission can only be requested in real time. You can request it, for example, with the following function.
<br><br>
<p>
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/requestrecordaudioandroidpermission.jpg" alt="Requesting android.permission.RECORD_AUDIO android permission">
</p>
</details>