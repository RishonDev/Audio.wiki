Welcome to the Audio wiki!

Here you can find on how to use the audio library .

Just a few lines to play a audio files. Current Supported File formats: .wav, mp3(Currently glitchy at the moment)

.wav File:
```
public class PlayAudio{
    public static void main(String[] args){
        AudioWAV playWaveFile = new AudioWAV("/Users/rishon/randomSound.wav");
        playWaveFile.play();
    }


}
```
MP3 File:
```
public class PlayAudio{
    public static void main(String[] args){
        AudioMP3 playMPThreeFile = new AudioMP3("/Users/rishon/randomSound.mp3");
        playWaveFile.play();
    }


}
```
(This doesn't work unfortunately as of v1.1.0, so please be patient about this)


Interested to learn and use it? Then let's continue.