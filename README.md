# TextTransform Releases

Official Windows installers for TextTransform.

## Latest version 1.0.31

[Download TextTransform for Windows](https://github.com/Doma-Sapiens/texttransform-releases/releases/latest/download/TextTransformSetup.exe)

[Release notes and SHA-256 checksums](https://github.com/Doma-Sapiens/texttransform-releases/releases/tag/v1.0.31)

Version 1.0.31 removes the warning and recovery banner when Windows sends a dictated passage but the editor cannot confirm the full text. If any text is missing, choose "Open result" from the TextTransform tray menu before exiting the app.

Meetings now recognizes Zoom calls when Amanu is running, handles more Zoom mute controls and stops recording when the call ends even if Zoom stays open. Separate indicators show microphone and call audio activity.

The standard Windows app includes the free Meetings tab (beta). Use it to import audio or video, record calls and search saved transcripts. Install the local transcriber from the Meetings tab before recording or importing. Recording calls requires Windows 11.

Call detection and microphone mute depend on the meeting app and Windows. Stop recording for private conversations. Browser recordings can include sound from other tabs. Check speaker labels and short replies against the audio when accuracy matters.

Known issue. The first attempt to capture selected text can fail with InputSourceUnavailable. The installed cold-start failure is documented in the 1.0.17 release validation report.

System, Light and Dark appearance modes remain available. Dictation stops automatically at the ten-minute limit, and the completed dictation result is also kept in the clipboard. Informational dialogs have one OK action.

Anonymous aggregate counts for completed setup, first launch and the first successful result can be disabled in General settings. No text, API keys, email or user/device identifiers are sent.

TextTransformSetup-Yandex.exe contains the same application. The website uses it for campaign links. Everyone who uses that installer shares the same campaign label.

Installers are unsigned while the app is in early release, so Windows or Chrome may show a warning. Previous releases remain available in the release history.
