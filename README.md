# TextTransform Releases

Official Windows installers for TextTransform.

## Latest version 1.0.35

[Download TextTransform for Windows](https://github.com/Doma-Sapiens/texttransform-releases/releases/latest/download/TextTransformSetup.exe)

[Release notes and SHA-256 checksums](https://github.com/Doma-Sapiens/texttransform-releases/releases/tag/v1.0.35)

In the Zoom desktop app for Windows, select part or all of a draft in the meeting chat and use your usual TextTransform shortcut. In replacement mode, TextTransform updates the selection in place and leaves the message unsent. This fix covers the built-in meeting chat with the Russian or English Zoom interface.

TextTransform uses Ctrl+C to read the selection and checks the draft and selection again before pasting. Windows clipboard history may retain a copy. If you copy something else during processing, TextTransform cancels the replacement and preserves the new clipboard content.

Version 1.0.34 saves your microphone and the other participants together in one MP3 or FLAC as soon as a meeting recording ends. Choose "Open folder" to select the file in Explorer. For older recordings, TextTransform creates the file on first use if the audio tracks are still available. If you turn off "Keep audio", the file is removed after successful transcription.

Automatic recordings of Kontur.Talk stop after five minutes without sound on either track or signs of an active call. This timeout does not apply to manual recordings. When Windows sleeps, the current recording ends at the last sample before sleep.

TextTransform checks the Zoom microphone controls faster. If TextTransform cannot confirm that your microphone is on, it pauses the microphone track while continuing to record other participants. After seven seconds, it warns you once per meeting. Show the Zoom toolbar and check your microphone to resume recording.

The Meetings list now flags recordings with a prolonged interruption or no detected microphone audio. This applies to new Zoom recordings.

In Meetings, turn on automatic recording to choose when to transcribe calls. "Always" keeps the previous behavior. "Never" saves the recording without starting transcription. "Ask after each meeting" shows a notification with "Transcribe" and "Not now" after recording ends.

Closing the notification keeps the recording. You can play it or start transcription later in Meetings. Audio stays on your computer until transcription succeeds, even if you chose to keep only the text afterward. Manual recordings and file imports still start transcription automatically.

The standard Windows app includes the free Meetings tab (beta). Use it to import audio or video, record calls and search saved transcripts. Install the local transcriber from the Meetings tab before recording or importing. Recording calls requires Windows 11.

Call detection and microphone mute depend on the meeting app and Windows. Stop recording for private conversations. Browser recordings can include sound from other tabs. Check speaker labels and short replies against the audio when accuracy matters.

Known issue. The first attempt to capture selected text can fail with InputSourceUnavailable. The installed cold-start failure is documented in the 1.0.17 release validation report.

System, Light and Dark appearance modes remain available. Dictation stops automatically at the ten-minute limit, and the completed dictation result is also kept in the clipboard. Informational dialogs have one OK action.

Anonymous aggregate counts for completed setup, first launch and the first successful result can be disabled in General settings. No text, API keys, email or user/device identifiers are sent.

TextTransformSetup-Yandex.exe contains the same application. The website uses it for campaign links. Everyone who uses that installer shares the same campaign label.

Installers are unsigned while the app is in early release, so Windows or Chrome may show a warning. Previous releases remain available in the release history.
