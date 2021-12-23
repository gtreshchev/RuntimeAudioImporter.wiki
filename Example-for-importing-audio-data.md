<p align="center">
<img src="" alt="">
</p>

This process can be represented by several points:
1. Create Runtime Audio Importer.
2. Bind to all required delegates ("On Progress" and "On Result").
3. Import audio from file or buffer.
4. Play the imported sound wave received through the OnResult delegate.

***

First, you need to create a Runtime Audio Importer object.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/createruntimeaudioimporter.jpg" alt="Create Runtime Audio Importer node">
</p>

***

If you want to track the progress of importing audio data (for example, to implement a loading screen), then you need to bind to the "On Progress" delegate.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindeventtoonprogress.jpg" alt="An example of binding to the On Progress delegate">
</p>

***

To know when the import process is complete, as well as to get the SoundWave reference, you need to bind to the "On Result" delegate.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindeventtoonresult.jpg" alt="An example of binding to the On Result delegate">
</p>

***

To start importing, call the appropriate function. You can import audio data from both compressed and uncompressed formats.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importaudio.jpg" alt="Import Audio nodes examples">
</p>

***

After the import is finished, you will get the SoundWave from the "On Result" delegate.