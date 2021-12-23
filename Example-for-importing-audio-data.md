This process can be represented by several points:
1. Create Runtime Audio Importer.
2. Bind to all required delegates ("On Progress" and "On Result").
3. Import audio from file or buffer.
4. Play the imported sound wave received through the OnResult delegate.

First, you need to create a Runtime Audio Importer object.

![Create Runtime Audio Importer node](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/createruntimeaudioimporter.jpg)

If you want to track the progress of importing audio data (for example, to implement a loading screen), then you need to bind to the "On Progress" delegate.

![An example of binding to the On Progress delegate](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindtoonprogress.jpg)

To know when the import process is complete, as well as to get the SoundWave reference, you need to bind to the "On Result" delegate.

![An example of binding to the On Result delegate](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindtoonresult.jpg)

To start importing, call the appropriate function. You can import audio data from both compressed and uncompressed formats.

![Import Audio From File node example](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importaudiofromfile.jpg)

![Import Audio From Buffer node example](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importaudiofrombuffer.jpg)

![Import Audio From RAW File node example](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importaudiofromrawfile.jpg)

![Import Audio From RAW Buffer node example](https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importaudiofromrawbuffer.jpg)

After the import is finished, you will get the SoundWave from the "On Result" delegate.