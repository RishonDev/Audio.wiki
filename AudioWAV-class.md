The AudioWAV class is for playing ```.wav``` files. Let's see how to do that.

Initiate the class in your file like this:

```AudioWAV wavPlayer = new AudioWAV("THE PATH OF YOUR FILE GOES HERE");```

Replace ```THE PATH OF YOUR FILE GOES HERE``` with the path of your wav file.

you can also replace ```wavPlayer``` with any name you like as long it complies with the Java's variable rules.

Here is a list of functions in the AudioWAV class:

| Syntax      | Description |
| ----------- | ----------- |
| ```setFile(String File)```| changes the file passed through the argument ```File```|

| ```getFile()```  | Returns the instance of the ```java.io.File``` class containing the ```.wav``` file|

| ```getClip()```  | returns the instance of the ```javax.sound.sampled.Clip``` class|

|```play()```      | plays the given audio file passed to the ```setFile()``` Function or the constructor AudioWav()|

|```start()```    | starts playing the given audio file.it requires a loop with ```Thread.sleep()``` to continue playing.|

| ```stop()```    | stops playing the file.|
| ```isAudioPlaying()``` | returns a ```boolean```. ```true``` if the audio file is playing, ```false``` if it's not playing.|
|```drain()``` | Drains queued data from the line by continuing data I/O until the data line's internal buffer has been emptied. This method blocks until the draining is complete. |
| ```getLengthOfMedia()```| Gets the total media length(or time length of the audio)|
| ```setSecondsPlayed(float secondsPlayed())```| Sets the starting point of the media. if it's 1 second, it will skip one second and etc.|
|```playRepeatedly(int numberOfTimesToBePlayed)```| loops the audio the number of times passed to the parameter 
|```getAudioInputStreamStream()```| returns the instance of```Java.sound.sampled.AudioInputStream``` class |
|```deleteFile()```| deletes the given Audio file.|
| ```getFilePath()```| returns the file path|
|```getFileName()```| returns the file name |

now you know what each function does, now you can implement it in your program.
