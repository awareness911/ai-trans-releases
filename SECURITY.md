# AI Trans security and privacy

[User guide](README.md) · [Releases](https://github.com/awareness911/ai-trans-releases/releases) · [General questions](https://github.com/awareness911/ai-trans-releases/issues)

## Report a vulnerability

**Keep the details private.** If the repository offers **Security → Report a vulnerability**, use [GitHub's private reporting form](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-a-vulnerability/privately-reporting-a-security-vulnerability). If that option is unavailable, open a public issue asking for a private contact method. Leave out reproduction steps and sensitive details until a private channel is available.

For a private report, include the app version, Windows build, affected viewer or provider, expected behavior, observed impact and the smallest example that reproduces the issue. Use synthetic selections and dummy credentials. Omit real API keys, clipboard contents, private documents, unredacted screenshots and `key.bin`.

If a credential was exposed, revoke it with its provider, issue a replacement and review recent usage. Removing a screenshot or deleting a local file cannot invalidate an exposed key.

## What leaves your device

Translation requests go directly from your computer to your configured service. AI Trans does not relay those requests through a developer-operated translation server. The provider receives your text and may apply its own data retention or review policies. For example, Google's [Gemini API terms](https://ai.google.dev/gemini-api/terms) describe how unpaid services may use content for product improvement and human review. See also [Google's privacy policy](https://policies.google.com/privacy).

Avoid submitting passwords, private keys, financial details, medical records or confidential documents.

| Action | Destination and data |
| --- | --- |
| Enter a key | The app checks key prefixes locally. Detection alone sends no network request. |
| Translate uncached text | The selected provider receives the text, translation instructions and authentication header over HTTPS. The provider's policies govern retention, pricing and downstream processing. |
| Configure a custom endpoint without a model ID | On use, AI Trans may request the provider's model list with your key. Supply `#model-id` to specify the model directly. |
| Use OpenRouter for an uncached translation | The app first fetches the public model catalog without a key or text. Missing or unverified pricing blocks the translation. |
| Check for updates | The app queries GitHub for release metadata after activation and every six hours while running. GitHub receives standard connection data such as your IP address. The update client does not send your translation text or API key. |
| Play speech | AI Trans uses installed Windows voices and passes synthesized audio to the player in memory. |

**Auto-translate is opt-in.** While enabled, a mouse drag or double-click in another application can trigger a request without a preview. Closing the main window leaves AI Trans in the system tray. Disable automatic translation before opening sensitive documents, or choose **Exit** to stop the app.

### Provider boundaries

The translation client disables automatic redirects and cookies. Recognized key prefixes that conflict with a configured destination are rejected. Custom endpoints must use HTTPS and cannot contain embedded login credentials or query parameters.

Always verify the destination before confirming a compatible provider. HTTPS protects the connection, but the receiving service can read the request. A familiar hostname in a path, a provider label or a masked key does not establish that a service is trustworthy.

## Local data

| Data | Storage and lifetime |
| --- | --- |
| Active provider profile | On explicit save, successful translation or window close, AI Trans saves the key and destination together to `%LOCALAPPDATA%\ScreenTranslator\key.bin` using Windows DPAPI with [CurrentUser scope](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.dataprotectionscope). Software running as the same Windows user may also be able to decrypt it. |
| Provider approval | Applies only to the current session. Restoring settings sends no translation request. |
| Interface preferences | `language.txt` and `theme.txt` under `%LOCALAPPDATA%\ScreenTranslator`. |
| Translation cache | Up to 100 source and result pairs in process memory. Results are eligible for reuse for ten minutes. At capacity, the least recently used entry is evicted. Expired entries may remain in memory until replaced, cleared or the process exits. |

Use the delete button next to the API key and confirm to forget the saved provider profile. To remove it manually, **exit AI Trans from the tray first**, then delete only `%LOCALAPPDATA%\ScreenTranslator\key.bin`. Changing providers or clearing the visible field does not necessarily remove an earlier saved Gemini key.

## Selection and clipboard

AI Trans reads selected text through Windows accessibility APIs where available. It can also request a copy from the foreground application. SumatraPDF has a dedicated selection-copy path. The app checks the clipboard change and attempts to restore the previous contents without overwriting a newer user copy.

Clipboard restoration is best effort, especially for images, files and custom formats. Other applications, clipboard managers or Windows clipboard history may retain copied text. The **Copy** button deliberately places the result on the clipboard.

Recognized password fields and several common credential patterns are filtered. These checks can miss private information and can also block harmless examples. Review what you select, especially when working with personal records, source code or confidential documents.

## Update integrity

The updater reads release metadata from the configured repository, `awareness911/ai-trans-releases`. Installation starts when you choose an available update. The x64 updater accepts only the Ai.Trans.exe release asset, checks the x64 executable header and the release URL, limits the download to 512 MiB, and compares its byte count and SHA-256 digest with the release metadata before replacing the executable.

The digest checks the download against metadata from the same release source. It does not independently authenticate the publisher or protect against a compromised release account.

## Review scope

The automated tests use simulated translation services. Desktop checks exercise selection and shortcut handling with local documents. Passing these checks does not establish how a third-party provider handles data or constitute an independent security audit.
