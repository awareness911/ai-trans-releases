# AI Trans

**Translate selected text on Windows without leaving the page.** Highlight a passage in a browser or PDF reader and press <kbd>Ctrl</kbd> + <kbd>Q</kbd>. A popup shows the original and its translation beside the selection.

**[Download for Windows x64](https://github.com/awareness911/ai-trans-releases/releases/latest/download/Ai.Trans.exe)** · [Release notes](https://github.com/awareness911/ai-trans-releases/releases/latest) · [Quick start](#quick-start) · [Providers](#providers) · [Security & privacy](SECURITY.md)

<p align="center">
  <img src="docs/images/english-light.png" width="48%" alt="English interface in light mode translating an English sentence into Arabic">
  <img src="docs/images/arabic-dark.png" width="48%" alt="Arabic interface in dark mode with provider settings open">
</p>

AI Trans asks the model to translate primarily Arabic text into English and other text into Modern Standard Arabic. The interface language is independent of the translation direction.

## What's new in v1.1.2

- **Compare the two texts side by side.** The main window puts the translation on a tinted background. Switching between English and Arabic reverses the panes and direction arrow. Light and dark themes use the same layout.
- **Resize the selection popup.** Drag its right edge, bottom edge or lower-right corner. The expand button switches between compact and wide views.
- **Scroll long passages independently.** Each pane has its own slim scrollbar outside the text. Hover over the handle to widen it, drag it, or click above or below it to move by one page.
- **Keep provider settings out of the way.** Click the provider name in the title bar to show or hide the key and model fields. A saved profile starts collapsed.
- **Remember your provider.** AI Trans encrypts one API key, provider address and model together using Windows DPAPI for the current account. Click the disk icon to save immediately. The app also saves valid settings after translation or when you close the window or exit. Saving another profile replaces the previous one.
- **Choose a service.** Use the arrow beside Provider or paste an HTTPS endpoint. Native Claude Messages, DeepL and Responses requests are supported alongside Gemini and Chat Completions.
- **Keep control of the destination.** Switching to a different endpoint clears a restored key from the form. Check the destination and pricing when prompted. Delete the saved copy with the trash icon.
- **Read in either direction.** The interface adapts to Arabic or English. URLs and keys keep their original direction.

To upgrade from v1.1.1, open AI Trans and choose **Update to 1.1.2** when it appears. For a manual upgrade, follow step 1 below.

## Quick start

**Requirements** · Windows 10 build 19041 or later on x64, an internet connection and a provider API key. The download includes the .NET runtime.

1. Download [Ai.Trans.exe](https://github.com/awareness911/ai-trans-releases/releases/latest/download/Ai.Trans.exe) and open it from a folder where you can save files. No installer is required. If you are upgrading manually, exit the previous copy from the tray first.
2. Click **Set up provider** or the current provider name if the fields are hidden. Enter your own **API Key**. Check the detected provider before translating. If necessary, fill in **Provider** using the examples below.
3. To switch from the default Arabic interface, click **English** in the title bar. Try a short, non-sensitive sentence in the main window. Press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> or click **Translate**.

| Action | How to use it |
| --- | --- |
| Translate a selection once | Select up to 30,000 characters and press **Ctrl + Q**. Auto-translate can stay off. |
| Translate as you read | Enable **Auto-translate**, then drag over text or double-click a word in another app. |
| Work with the result | Copy, listen or expand the popup. Press **Esc** while the popup has focus to close it. |
| Stop a manual request | Click **Cancel** or press **Ctrl + Enter** again. |
| Quit completely | Right-click the system tray icon and choose **Exit**. Closing the main window leaves the app running. |

> [!IMPORTANT]
> **Auto-translate can send selected text to your provider without another click.** Turn it off before working with sensitive documents. For more control, keep it off and use **Ctrl + Q**.

## Providers

Enter the key only in **API Key**. Recognized key formats include Gemini, OpenRouter, Groq, OpenAI project keys and Anthropic. Detection identifies a likely provider without sending test requests. It does not validate the key or check your balance.

| What you want | What to enter in **Provider** |
| --- | --- |
| Use the detected provider and its default model | Leave blank after checking the displayed name |
| Identify an ambiguous key | `DeepSeek`, `OpenAI`, `Gemini`, `OpenRouter`, `Groq` or `Anthropic` |
| Select a model | `gemini-3.5-flash-lite` or `OpenAI#gpt-4.1-mini` |
| Use OpenRouter's [free model router](https://openrouter.ai/docs/guides/routing/routers/free-router) | `openrouter/free` or a supported `provider/model:free` ID |
| Claude Messages | `Anthropic#claude-haiku-4-5` |
| DeepL | `DeepL` for Pro or `DeepLFree` for Free |
| OpenAI Responses | `https://api.openai.com/v1/responses#gpt-4.1-mini` |
| Azure OpenAI v1 | `https://your-resource.openai.azure.com/openai/v1#deployment-name` |
| Additional Chat Completions services | `Mistral`, `Together#model-id`, `xAI#model-id`, `Cerebras#model-id` or `HuggingFace#model-id` |
| Connect an OpenAI-compatible service | `https://example.org/v1#model-id` |

Replace the example host and model with your provider's values. Custom services need an HTTPS endpoint that accepts OpenAI-compatible requests with a bearer key. Other protocols require a separate integration. For a custom URL without a model, AI Trans queries the service's model list. If it cannot identify a single model, append `#model-id`. Review the destination and pricing before confirming. Providers may charge for requests or enforce rate limits.

If OpenRouter pricing cannot be verified, retry later or select a listed free model. The app also sends a zero-price limit with the translation request.

## Security & privacy

- Translation uses an external API. The provider receives the translation request and the credential needed to authorize it.
- Windows protects the saved provider settings with DPAPI. Use the trash icon to remove the local copy. Other software running as your Windows account can access it.
- The app skips recognized password fields and blocks several common credential patterns. These checks cannot identify every sensitive passage.
- Selection capture can temporarily use the Windows clipboard. The app attempts to restore its previous contents.

See [SECURITY.md](SECURITY.md) for local storage, cache behavior, update verification and private reporting.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Warning beside **Ctrl + Q** | Close duplicate instances or another app using the shortcut. AI Trans retries registration automatically. |
| No text detected | Check that the passage can be copied as text. Scanned images need OCR first. Try a shorter selection or paste it into the main window. |
| The provider is unclear | Enter its name or HTTPS endpoint. Check that the key belongs to that service. |
| No audio | Install the corresponding Arabic or English speech voice in Windows settings. |

## Verify your download

Download [SHA256SUMS.txt](https://github.com/awareness911/ai-trans-releases/releases/latest/download/SHA256SUMS.txt) from the same release as the executable. From the download folder, run this command in PowerShell and compare the full hash with the entry for `Ai.Trans.exe`.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Ai.Trans.exe
```

If the values differ, do not run the file. See [Update integrity](SECURITY.md#update-integrity) for the limits of this check.

## Support

This repository distributes Windows releases and documentation. For a reproducible issue, include the app version, Windows version, provider name and steps using sample text in a [bug report](https://github.com/awareness911/ai-trans-releases/issues). For security concerns, follow the [private reporting instructions](SECURITY.md#report-a-vulnerability).

