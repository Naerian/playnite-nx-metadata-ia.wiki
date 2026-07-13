# Maintenance, backups, and security

The **Maintenance** tab contains configuration backup and obsolete media cleanup tools.

## Exporting settings

Export creates a portable Metadata AI configuration backup containing templates, rules, provider choices, media settings, vocabulary, and credentials required by the extension.

Credentials are protected with Windows Data Protection API (DPAPI) for the current Windows user. This prevents casual plain-text scanning, but it is not a portable password vault. An encrypted backup may not be decryptable under a different Windows account or machine.

Keep backup files private even when credentials are protected.

## Importing settings

Use Import after reinstalling Playnite or before reproducing the same setup. Review provider endpoints, model availability, local server paths, and media credentials after import because external services may have changed.

## Replaced media cleanup

When Metadata AI replaces an internal Playnite cover, icon, or background, it updates the game reference first and removes the old file only when no other game still references it.

The maintenance scan searches Playnite's game media storage for unreferenced image files. It reports the file count and recoverable size before deletion and asks for confirmation.

The cleanup deliberately avoids deleting referenced media. As with any library-wide cleanup, keep a Playnite backup when the library is valuable.

## Credential storage

- Provider and media keys are stored through the extension settings.
- Secret values are protected with DPAPI rather than left as readable plain text.
- Password fields hide values in the settings UI.
- The extension never makes consumer subscriptions usable as API credit.

## Privacy considerations

Cloud AI providers receive the prompt content needed to generate metadata, which can include the game name and selected current/official metadata. Media services receive game search terms. LM Studio and Ollama keep AI generation local, although enabled external media sources still receive search requests.

