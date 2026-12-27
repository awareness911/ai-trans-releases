# AI Trans

**Translate selected text on Windows without leaving the page.** Highlight a passage in a browser or PDF reader and press <kbd>Ctrl</kbd> + <kbd>Q</kbd>. A popup shows the original and its translation beside the selection.

**[Download for Windows x64](https://github.com/awareness911/ai-trans-releases/releases/latest/download/Ai.Trans.exe)** · [Release notes](https://github.com/awareness911/ai-trans-releases/releases/latest) · [Quick start](#quick-start) · [Providers](#providers) · [Security & privacy](SECURITY.md)

<p align="center">
  <img src="docs/images/english-light.png" width="48%" alt="English interface in light mode translating an English sentence into Arabic">
  <img src="docs/images/arabic-dark.png" width="48%" alt="English interface in dark mode translating an Arabic sentence into English">
</p>

AI Trans asks the model to translate primarily Arabic text into English and other text into Modern Standard Arabic. The interface language is independent of the translation direction.

## What's new in v1.1.1

- **Keep the result in sync.** Editing the source clears the previous translation and disables its copy and speech buttons. Selections above 30,000 characters are rejected before trimming.
- **Get clearer Gemini failures.** AI Trans skips retries for invalid requests and rejected keys, respects server cooldowns and discards replies without a successful finish status.
- **Check OpenRouter pricing before sending text.** AI Trans checks the public catalog for each uncached translation. If it cannot verify zero pricing, it stops before sending your key or text.
- **Forget a saved Gemini key.** Click the delete icon beside the API key and confirm. This removes the local copy. To revoke a key, use your provider’s dashboard.
- **Read across displays.** The popup uses the target monitor’s scaling. The translation cache keeps frequently used results when it reaches capacity.

**Already using AI Trans?** Open the main window and choose **Update to 1.1.1** when it appears. The app checks GitHub on launch and every six hours while running. You can also [download the release manually](https://github.com/awareness911/ai-trans-releases/releases/latest).

## Quick start

**Requirements** · Windows 10 build 19041 or later on x64, an internet connection and a provider API key. The download includes the .NET runtime.

1. Download [Ai.Trans.exe](https://github.com/awareness911/ai-trans-releases/releases/latest/download/Ai.Trans.exe) and open it from a folder where you can save files. No installer is required. If you are upgrading manually, exit the previous copy from the tray first.
2. Enter your own **API Key**. Check the detected provider before translating. If necessary, fill in **Provider** using the examples below.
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
| Connect an OpenAI-compatible service | `https://example.org/v1#model-id` |

Replace the example host and model with your provider's values. For a custom URL without a model, AI Trans queries the service's model list. If it cannot identify a single model, append `#model-id`. Review the destination and pricing before confirming. Providers may charge for requests or enforce rate limits.

If OpenRouter pricing cannot be verified, retry later or select a listed free model. The app also sends a zero-price limit with the translation request.

## Security & privacy

- Translation uses an external API. The provider receives the translation request and the credential needed to authorize it.
- Windows protects a saved Gemini key under the current user account. Use the delete button beside the key to forget a saved Gemini key. Other provider keys are session-only. **Exit** from the tray to end the session.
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
