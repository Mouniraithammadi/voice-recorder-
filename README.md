# Android Voice Recorder

A single-screen Java app for recording a short microphone clip and listening to it on the same device.

## Try a recording

1. Open the project root in Android Studio and let Gradle sync. The app compiles against Android SDK 33 and supports API 24 or later.
2. Run the app on a device with a microphone and grant recording permission.
3. Start recording, speak for a few seconds, stop, then play back the clip.

## Recording format

[MainActivity.java](app/src/main/java/com/project/voicerecorder/MainActivity.java) uses Android's `MediaRecorder` with the AMR-NB encoder and a 3GPP container. The output filename is `recordFile.mp3`, so an external player expecting MP3 audio may reject it.

The app reuses the same filename. Copy a recording you want to keep before recording another clip.
