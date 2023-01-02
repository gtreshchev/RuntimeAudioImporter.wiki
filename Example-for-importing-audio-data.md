This process can be represented by several steps:
1. Create Runtime Audio Importer.
2. Bind to all required delegates (**On Progress** and **On Result**).
3. Import audio from file or buffer.
4. Play the imported sound wave received through the **On Result** delegate (more info [here](https://github.com/gtreshchev/RuntimeAudioImporter/wiki/Example-for-playing-sound-waves))

<details>
<summary>Blueprints example</summary>

***

First, you need to create a Runtime Audio Importer object.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/createruntimeaudioimporter.jpg" alt="Create Runtime Audio Importer node">
</p>

***

If you want to track the progress of importing audio data (for example, to implement a loading screen), then you need to bind to the **On Progress** delegate. You can do so by pulling the event pin from the bind event node.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindeventtoonprogress.jpg" alt="An example of binding to the On Progress delegate">
</p>

***

To know when the import process is complete, as well as to get the SoundWave reference, you need to bind to the **On Result** delegate.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindeventtoonresult.jpg" alt="An example of binding to the On Result delegate">
</p>

***

To start importing, call the appropriate function. You can import audio data from both compressed and uncompressed formats.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importaudio.jpg" alt="Import Audio nodes examples">
</p>

***

After the import is finished, you will get the SoundWave from the **On Result** delegate.

</details>

<details>
<summary>C++ example</summary>
This is a basic code example for importing audio from a file.

For importing, the example uses the **ImportAudioExample** function located in the **UImportAudioClassExample** class in the **EXAMPLEMODULE** module.

Don't forget to add the **RuntimeAudioImporter** module as either **PublicDependencyModuleNames** or **PrivateDependencyModuleNames** to **.Build.cs**, and to your project's **.uproject**.

**Header file (.h):**
```c++
#pragma once

#include "CoreMinimal.h"
#include "UObject/Object.h"
#include "ImportAudioClassExample.generated.h"

UCLASS(BlueprintType)
class EXAMPLEMODULE_API UImportAudioClassExample : public UObject
{
	GENERATED_BODY()

public:
	UFUNCTION(BlueprintCallable)
	void ImportAudioExample();

private:
	UPROPERTY()
	class URuntimeAudioImporterLibrary* RuntimeAudioImporter;
};
```

**Source file (.cpp):**
```c++
#include "ImportAudioClassExample.h"
#include "RuntimeAudioImporterLibrary.h"

void UImportAudioClassExample::ImportAudioExample()
{
	RuntimeAudioImporter = URuntimeAudioImporterLibrary::CreateRuntimeAudioImporter();

	if (!IsValid(RuntimeAudioImporter))
	{
		UE_LOG(LogTemp, Error, TEXT("Failed to create audio importer"));
		return;
	}

	RuntimeAudioImporter->OnProgressNative.AddWeakLambda(this, [](int32 Percentage)
	{
		UE_LOG(LogTemp, Log, TEXT("Audio importing percentage: %d"), Percentage);
	});

	RuntimeAudioImporter->OnResultNative.AddWeakLambda(this, [this](URuntimeAudioImporterLibrary* Importer, UImportedSoundWave* ImportedSoundWave, ETranscodingStatus Status)
	{
		if (Status == ETranscodingStatus::SuccessfulImport)
		{
			UE_LOG(LogTemp, Warning, TEXT("Successfully imported audio with sound wave %s"), *ImportedSoundWave->GetName());
			// Here you can handle ImportedSoundWave playback, like "UGameplayStatics::PlaySound2D(GetWorld(), ImportedSoundWave);"
		}
		else
		{
			UE_LOG(LogTemp, Error, TEXT("Failed to import audio"));
		}

		RuntimeAudioImporter = nullptr;
	});

	RuntimeAudioImporter->ImportAudioFromFile(TEXT("C:/Folder/Example.mp3"), EAudioFormat::Auto);
}
```
</p>

</details>