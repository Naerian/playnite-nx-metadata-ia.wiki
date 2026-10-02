# Automation and batch actions

Metadata AI supports single-game review, selected-game batches, the current filtered list, individual field actions, and automatic processing after import.

## Game context menu

Right-click a game to access:

- Generate and review AI metadata.
- Generate and apply AI metadata.
- Metadata-only or media-only actions where available.
- Individual media kinds or field-focused actions.

Review mode generates the result and opens Playnite's edit workflow with the proposed values loaded. Nothing should be committed until the edit is accepted.

**Preview and choose Metadata AI changes** provides a more detailed, non-destructive workflow. It compares current and proposed values field by field, shows provenance/confidence-based recommendations, and lets you select metadata and media changes independently. Recommendations are calculated locally and do not replace manual review.

## Extensions menu

The main **Extensions > Metadata AI** menu includes actions for:

- All games in the current list.
- Selected games only.
- Descriptions, tags, categories, genres, features, companies, ratings/regions, links, sorting names, and media.

The all-games action asks for confirmation and refers to the games currently visible in the list. Large batches can take time and consume provider quota.

## Cancellation and errors

Progress dialogs can be cancelled. Cancellation stops new work immediately and closes the dialog even if the provider is still responding. Completed games remain updated; the summary distinguishes cancellation from provider or parsing errors.

Metadata batches process **one game at a time**, so spellings already saved in Playnite can be reused on later games. If a free provider runs out of quota or becomes saturated, Metadata AI can probe the next enabled profile and continue the batch. When a batch finishes or is cancelled, the progress window should close on its own; if the provider fails mid-batch, the result window lists every unmodified game and its reason.

When a batch stops, reaches a provider limit, or cannot update some entries, that result window stays readable (long reasons wrap). Depending on the action, the window can **Retry pending**, **Copy list**, or **Export list** for later review.

Provider JSON bodies are converted into shorter user-facing explanations. A game may remain unchanged because the apply rule preserved its current value, no reliable result existed, credentials were missing, or a previous error stopped the remaining batch; these cases are reported separately where possible.

## Previewing and applying selected changes

Previewing calls the configured provider and can consume quota, but writes nothing. Applying the preview reuses those generated results without another AI request. For a single game, cover, icon, and background candidates can be changed before applying.

Use **Select recommended**, **Select all**, or **Select none** as a starting point. Review warnings for low confidence, information loss, shorter descriptions, source conflicts, or replacement of existing data.

## New-game import

Enable **Automatically process newly imported games** under **Library > Import**. Choose metadata and media independently.

On the first activation, Metadata AI records the current library as known. Later library updates are compared against that baseline, and only newly detected games are processed.

Automatic media import does not ask the user to accept each cover, icon, and background. It uses the automatic source and quality rules. Configure conservative apply modes before enabling it.

## Before a large batch

1. Export the current Metadata AI settings.
2. Back up the Playnite library if the changes are important.
3. Test several representative games from different sources.
4. Check overwrite and append rules.
5. Confirm provider limits and media credentials.

After applying changes, **Advanced > Maintenance > Change history and recovery** records recent Metadata AI operations and can restore selected games or an operation to its previous state. Restoration may overwrite later manual edits to the same fields, so inspect the affected fields first.

