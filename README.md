# TextTransform Releases

Official Windows installers for TextTransform.

## Latest version 1.0.27

[Download TextTransform for Windows](https://github.com/Doma-Sapiens/texttransform-releases/releases/latest/download/TextTransformSetup.exe)

[Release notes and SHA-256 checksums](https://github.com/Doma-Sapiens/texttransform-releases/releases/tag/v1.0.27)

Version 1.0.27 fixes automatic text replacement when the Windows clipboard is empty, for example after starting Windows. If you copy something while TextTransform is processing your selection, the new clipboard contents stay available.

Known issue. The first attempt to capture selected text can fail with InputSourceUnavailable. The installed cold-start failure is documented in the 1.0.17 release validation report.

System, Light and Dark appearance modes remain available. Recording stops automatically at the ten-minute limit, and the completed dictation result is also kept in the clipboard. Informational dialogs have one OK action.

Anonymous aggregate counts for completed setup, first launch and the first successful result can be disabled in General settings. No text, API keys, email or user/device identifiers are sent.

The release also includes TextTransformSetup-Yandex.exe: the same application/version with a shared campaign source label. The website chooses this variant for the matching advertising link. This label is identical for everyone using that installer; it is not an individual identifier.

Installers are unsigned while the app is in early release, so Windows or Chrome may show a warning. Previous releases remain available in the release history.

## Meetings beta for Windows

The optional prerelease adds local meeting recording, audio and video import, and a searchable transcript library. Call recording requires Windows 11. Download and install the prerelease manually.

[Meetings beta 1.0.28-beta.2](https://github.com/Doma-Sapiens/texttransform-releases/releases/tag/v1.0.28-beta.2)

Beta 2 improves mute handling, microphone switching and short replies. Call detection and mute support depend on the meeting app. Stop recording before a private conversation. In a browser, sound from other tabs may be included.
