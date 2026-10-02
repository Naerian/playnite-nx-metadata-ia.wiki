# Troubleshooting and FAQ

## The provider returns 401 or 403

Check the API key, provider preset, and account permissions. Consumer subscriptions do not normally grant API access.

## The provider returns 402

The account, model, or OpenRouter route requires credit. Check the selected model and provider balance. For OpenRouter, use the dedicated Free preset when you do not want paid routing.

## The provider returns 429 or reports high demand

The provider has reached a rate, token, daily, or capacity limit. Wait for the limit to reset, reduce batch size, choose another model/provider, or use LM Studio/Ollama locally.

## The model list is empty or incomplete

Enter the API key first, apply the provider, and use **Refresh models**. Providers only return models visible to that account, and some compatible endpoints do not implement model listing. The selector stays editable, so a valid custom or private identifier can be entered manually.

Updating Metadata AI or refreshing the list does not remove the saved model. If it is no longer advertised, it remains as a selectable custom entry. Applying a different provider intentionally replaces it with that provider's default.

## Gemini reports that the selected model does not exist

Refresh the model list and choose a stable general text model available to the API key's Google AI project. Metadata AI hides image, audio, embedding, experimental, preview, and redundant version entries from the normal list. Google consumer subscriptions and the Gemini application do not grant third-party API quota by themselves.

## A test succeeds but finds no candidates

For media sources, this means connectivity worked but the test game did not produce a usable match under the current filters. It is not necessarily an invalid key.

## OpenRouter Free returns an empty description

`openrouter/free` can route requests through different free models. Metadata AI retries once when all tokens required by the active template are empty. If it remains empty, no existing description is overwritten. Enable official context or choose a fixed model/provider for more consistent output.

## The requested synopsis is shorter than expected

Token length is an instruction to the model, not a deterministic word count. Try a stronger model, reduce the number of requested fields, keep only `{synopsis}` in the template, or add a precise extra instruction.

## Template headings use the wrong language

Default headings are localized. Text typed directly into a custom template is literal and must be translated manually. Generated token content follows the selected output language.

## Categories or tags vary between runs

LLMs are probabilistic. Enable preference for existing Playnite values and, if you want, local vocabulary memory. Use append carefully, set sensible maximums, and review the vocabulary periodically. When filling genres, tags, or features, Metadata AI also strips store branding and reuses spellings already in Playnite when they match; small differences across models or languages can still appear.

## A media source returns art for a different game

Update to the latest extension version. Current matching rejects weak titles and uses normalized aliases for edition suffixes. If the wrong result persists, report the exact Playnite title, source, platform, and candidate URL in a GitHub issue.

## No media is found even though the website has images

Check that the source is enabled for that media kind, its key is valid, and it appears in the priority overlay. Try **Load more**, relax strict quality, or select a less restrictive format. Website results and public APIs do not always expose the same assets.

## Why do 4K images appear when the final setting is 1080p?

The preset is the final output size, not a maximum source resolution. A 4K source can produce a cleaner 1080p crop. Use resolution or strict-quality priority to control automatic selection.

## Series or sorting name remains empty

Configure IGDB credentials under **Sources** and test the source. The lookup needs a reliable title match and a usable collection or franchise. A game may remain unchanged when it is a spin-off, remake, expansion, anthology, or ambiguous edition that cannot be placed safely among the principal releases.

The batch result gives the specific reason. Metadata AI prefers leaving the value empty or preserving the current one over inventing a series position.

## A batch stopped before every game was updated

The result window lists the unmodified games and reasons. If a free provider returned 429 or ran out of quota, Metadata AI may already have moved to the next enabled profile; otherwise use **Retry pending** after waiting or switching providers. Use **Copy list** or **Export list** to keep the report. Games completed before the stop remain updated. The progress window should close on its own when a batch finishes or is cancelled.

## The Extra Metadata Loader logo action is missing

Install Extra Metadata Loader, configure a valid SteamGridDB API key, and enable logo integration under **Media > Downloads**. Restart or refresh Playnite if Extra Metadata Loader was installed while Playnite was running. Logos are available as a per-game action and are not generated by AI.

## I edited a template but the game still shows the old description

**Fill empty only** keeps an existing Playnite description. Switch **Description** to **Overwrite**, or clear the current text, then generate again. **Generate and review** still previews the new template output even when fill-empty-only is selected.

## Where should bugs be reported?

Use [GitHub Issues](https://github.com/Naerian/playnite-nx-metadata-ia/issues). Include the extension version, Playnite version, provider/source, game title, action used, and a concise error description. Do not publish API keys.

