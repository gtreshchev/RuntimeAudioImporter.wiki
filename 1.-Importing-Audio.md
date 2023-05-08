The process of importing audio can be broken down into several steps:
1. Create a Runtime Audio Importer.
2. Bind to the needed delegates (**OnProgress** and **OnResult**).
3. Import audio from a file or buffer.
4. Play the imported sound wave received through the **OnResult** delegate (more info is [here](https://github.com/gtreshchev/RuntimeAudioImporter/wiki/Example-for-playing-sound-waves)).

<details>
<summary>Blueprints example</summary>

***

First, you need to create a Runtime Audio Importer object.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/createruntimeaudioimporter.jpg" alt="Create Runtime Audio Importer node">
</p>

***

To track the progress of importing audio data, you can bind to the On Progress delegate. This will allow you to monitor the progress and, for example, implement a loading screen. To bind to this delegate, you can simply pull the event pin from the bind event node.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindeventtoonprogress.jpg" alt="An example of binding to the On Progress delegate">
</p>

***

To be informed when the audio data import process is complete and to access the reference of the resulting sound wave, you must bind to the **On Result** delegate.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/bindeventtoonresult.jpg" alt="An example of binding to the On Result delegate">
</p>

***

Begin the audio import process by calling the relevant function, which can handle both compressed and uncompressed audio data formats.

<p align="center">
<img src="https://github.com/gtreshchev/RuntimeAudioImporter/raw/main/Resources/Documentation/importaudio.jpg" alt="Import Audio nodes examples">
</p>

***

Once the import process is complete, the resulting imported sound wave can be obtained through the **On Result** delegate.

</details>

<details>
<summary>C++ example</summary>
This is a basic code example for importing audio from a file.

The example uses the **ImportAudioExample** function located in the **UImportAudioClassExample** class within the **EXAMPLEMODULE** module.

Note: To successfully run the example, make sure to add the **RuntimeAudioImporter** module to either **PublicDependencyModuleNames** or **PrivateDependencyModuleNames** in the .Build.cs file, as well as to your project's **.uproject** file.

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
		if (Status == ERuntimeImportStatus::SuccessfulImport)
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