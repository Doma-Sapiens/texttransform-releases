# TextTransform Releases

Official Windows installers for TextTransform.

## Latest version 1.0.26

[Download TextTransform for Windows](https://github.com/Doma-Sapiens/texttransform-releases/releases/latest/download/TextTransformSetup.exe)

[Release notes and SHA-256 checksums](https://github.com/Doma-Sapiens/texttransform-releases/releases/tag/v1.0.26)

Version 1.0.26 fixes text selection in numbered lists and next to links and mentions in Slack. Replacing text beside a link or mention preserves it. TextTransform also recognizes successful multi-paragraph replacements in Telegram and skips the paste when an AI command returns the original text unchanged.

Known issue. The first attempt to capture selected text can fail with InputSourceUnavailable. The installed cold-start failure is documented in the 1.0.17 release validation report.

System, Light and Dark appearance modes remain available. Recording stops automatically at the ten-minute limit, and the completed dictation result is also kept in the clipboard. Informational dialogs have one OK action.

Anonymous aggregate counts for completed setup, first launch and the first successful result can be disabled in General settings. No text, API keys, email or user/device identifiers are sent.

The release also includes TextTransformSetup-Yandex.exe: the same application/version with a shared campaign source label. The website chooses this variant for the matching advertising link. This label is identical for everyone using that installer; it is not an individual identifier.

Installers are unsigned while the app is in early release, so Windows or Chrome may show a warning. Previous releases remain available in the release history.
