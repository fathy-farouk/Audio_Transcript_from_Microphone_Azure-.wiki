# Speech Transcript from Microphone as input source

## Using the Azure AI Speech SDK
![image](https://github.com/user-attachments/assets/f0d68fc9-ff4c-441a-aa6d-5123897c7489)

1. Use a **SpeechConfig** object to encapsulate the information required to connect to your Azure AI Speech resource. Specifically, its **location** and **key**.
2. Optionally, use an **AudioConfig** to define the input source for the audio to be transcribed. By default, this is the ** default system microphone** , but you can also specify an audio file.
3. Use the **SpeechConfig** and **AudioConfig** to create a **SpeechRecognizer** object. This object is a proxy client for the Speech to text API.
4. Use the methods of the **SpeechRecognizer** object to call the underlying API functions. For example, the **RecognizeOnceAsync()** method uses the Azure AI Speech service to asynchronously transcribe a **single spoken utterance** .
5. Process the response from the Azure AI Speech service. In the case of the **RecognizeOnceAsync()** method, the result is a **SpeechRecognitionResult** object that includes the following properties:
* Duration
* OffsetInTicks
* Properties
* Reason
* ResultId
* Text

If the operation was successful, the Reason property has the enumerated value RecognizedSpeech, and the Text property contains the transcription. 
* Other possible values for Result include 
* **NoMatch** (indicating that the audio was successfully parsed but no speech was recognized) 
* or **Canceled** , indicating that an error occurred (in which case, you can check the Properties collection for the CancellationReason property to determine what went wrong).

## output sample:

![image](https://github.com/user-attachments/assets/3462a563-88c9-4688-beb8-316ea2fea6a1)

