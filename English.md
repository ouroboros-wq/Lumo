# Lumo Translate 1.1.0 for Windows

**Proofreader (beta)** — Press Ctrl+Alt+G to review selected text locally. Check names, numbers and meaning before pressing Enter to replace the selection. Esc cancels.

[Download the x64 installer](https://github.com/ouroboros-wq/Lumo/releases/latest/download/Lumo-Setup.exe) · [Русский](README.md)

Lumo translates selected text and screen regions locally on Windows 10 and 11 x64. The app and installer currently use a Russian interface.

1. Run the unsigned installer and select **Установить** (Install). The installer downloads approximately 2.54 GB from GitHub and Hugging Face and checks both SHA-256 hashes. The release includes checksums for the installer and ZIP.
2. Select **Запустить Lumo** (Launch Lumo). Select text in any editor, hold **Ctrl** and press **C** twice.
3. Review the translation. When Lumo has focus, press **Enter** to replace the selection. If the chat still has focus, click **Вставить** (Paste) instead. Sending the message is up to you.

Select text and press **Ctrl+Alt+G** for local proofreading. Choose correction, clarity, business, conversational or shortening mode at the bottom left. Green highlights show edits above, red highlights show the affected source below. Edit the source and press **Ctrl+Enter** to rerun. Review the result before pressing **Enter** to replace the original selection or **Esc** to cancel. If Windows UI Automation cannot read the selection, paste manually and copy the result. Replacement uses the clipboard and plain text. The same 3,000-character limit applies.

Use **Ctrl+Alt+S** for screen OCR in English or Russian. Click **Копировать** to copy the result. Edit the source and press **Ctrl+Enter** to translate again. **Esc** hides the window.

Auto mode translates mostly Cyrillic input into English and other text into Russian. Choose a target manually for German, Spanish, French, Chinese or Japanese. The live counter shows the length of the original and the 3,000-character limit. For longer texts, Lumo shows how many characters to remove.

Drag any edge or corner to resize the window. The size is kept until you quit Lumo. Double-click the header to restore the default width and automatic height.

## Free use and updates

Starting with v1.0.3, Lumo is closed source and free to use for personal and professional purposes. Share the official download link. Redistribution and resale require permission. See the [terms of use](LICENSE).

For versions 1.0.0–1.0.4, exit Lumo via the tray menu, extract the [update ZIP](https://github.com/ouroboros-wq/Lumo/releases/latest/download/Lumo-Update.zip) into your existing installation folder, replace the matching files and start Lumo.exe. Keep your existing model and engine.

## Requirements and privacy

Allow 3 GB of disk space. We recommend at least 8 GB of RAM. Install the [Visual C++ x64 runtime](https://aka.ms/vc14/vc_redist.x64.exe), a Vulkan driver for GPU acceleration and the appropriate Windows OCR language packs for screen capture.

Lumo listens for keyboard shortcuts, reads copied text and checks the selection again before pasting. Windows clipboard history and syncing may retain copied data. Screenshots are processed in memory. Translation runs through llama.cpp on localhost without cloud API keys. The model unloads after three idle minutes.

## Uninstall

To uninstall, exit Lumo via the tray menu (**Выход**), then remove the installation folder and any shortcuts created on your desktop or in `shell:startup`. See [third-party notices](NOTICE.txt).
