# Maintenance, backups, and security

**Advanced > Maintenance** contains the setup assistant, configuration backup, obsolete media cleanup, library audit, diagnostics, and change recovery tools. They remain available regardless of whether advanced configuration fields are enabled.

## Setup assistant

Reopen the guided assistant to choose a safe configuration profile, provider, output language, and enabled fields. It only saves settings and never modifies games when it finishes. Existing installations are not reset automatically.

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

## Library audit and selective repair

The audit scans the current library, selected games, or one game for missing enabled metadata fields, broken media references, unreadable images, nearly blank assets, and low resolution. It distinguishes repairable issues from informational items that require review.

Select an issue to inspect its source and details. Metadata can be regenerated when a reliable value is available. Media repair only replaces an image when a clearly better valid candidate exists. Protect important media to keep it visible in reports while preventing automatic replacement.

## Diagnostics

**Export diagnostics** creates a text report with the extension version, Playnite path, enabled sources, and relevant settings. API keys and secrets are deliberately omitted. Attach this report to a private or public bug report only after checking any paths or library information you consider sensitive.

## Change history and recovery

Metadata AI records the latest 20 operations with affected games, changed fields, provenance, and media backups where needed. Open the complete history, the history for selected games, or one game's history from its context menu.

An operation or game can be restored to its previous Metadata AI state. Recovery can overwrite later manual edits to the same fields. Clearing history also removes its recovery media backups and cannot be undone.

## Credential storage

- Provider and media keys are stored through the extension settings.
- Secret values are protected with DPAPI rather than left as readable plain text.
- Password fields hide values in the settings UI.
- The extension never makes consumer subscriptions usable as API credit.
- Diagnostics and normal logs omit API keys and secrets.

## Privacy considerations

Cloud AI providers receive the prompt content needed to generate metadata, which can include the game name and selected current/official metadata. Media services receive game search terms. LM Studio and Ollama keep AI generation local, although enabled external media sources still receive search requests.

