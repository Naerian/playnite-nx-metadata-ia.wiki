# Automation and batch actions

Metadata AI supports single-game review, selected-game batches, the current filtered list, individual field actions, and automatic processing after import.

## Game context menu

Right-click a game to access:

- Generate and review AI metadata.
- Generate and apply AI metadata.
- Metadata-only or media-only actions where available.
- Individual media kinds or field-focused actions.

Review mode generates the result and opens Playnite's edit workflow with the proposed values loaded. Nothing should be committed until the edit is accepted.

## Extensions menu

The main **Extensions > Metadata AI** menu includes actions for:

- All games in the current list.
- Selected games only.
- Descriptions, tags, categories, genres, features, companies, ratings/regions, links, sorting names, and media.

The all-games action asks for confirmation and refers to the games currently visible in the list. Large batches can take time and consume provider quota.

## Cancellation and errors

Progress dialogs can be cancelled. Cancellation stops scheduling further work and should not open the manual media picker afterwards. Completed games remain updated; the summary distinguishes cancellation from provider or parsing errors.

Errors for multiple games are separated and displayed in a scrollable, theme-aware window. Provider JSON bodies are converted into shorter user-facing explanations.

## New-game import

Enable **Automatically process newly imported games** in the Import tab. Choose metadata and media independently.

On the first activation, Metadata AI records the current library as known. Later library updates are compared against that baseline, and only newly detected games are processed.

Automatic media import does not ask the user to accept each cover, icon, and background. It uses the automatic source and quality rules. Configure conservative apply modes before enabling it.

## Before a large batch

1. Export the current Metadata AI settings.
2. Back up the Playnite library if the changes are important.
3. Test several representative games from different sources.
4. Check overwrite and append rules.
5. Confirm provider limits and media credentials.

