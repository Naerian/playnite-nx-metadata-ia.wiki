# Troubleshooting and FAQ

## The provider returns 401 or 403

Check the API key, provider preset, and account permissions. Consumer subscriptions do not normally grant API access.

## The provider returns 402

The account, model, or OpenRouter route requires credit. Check the selected model and provider balance. For OpenRouter, use the dedicated Free preset when you do not want paid routing.

## The provider returns 429 or reports high demand

The provider has reached a rate, token, daily, or capacity limit. Wait for the limit to reset, reduce batch size, choose another model/provider, or use LM Studio/Ollama locally.

## A test succeeds but finds no candidates

For media sources, this means connectivity worked but the test game did not produce a usable match under the current filters. It is not necessarily an invalid key.

## OpenRouter Free returns an empty description

`openrouter/free` can route requests through different free models. Metadata AI retries once when all tokens required by the active template are empty. If it remains empty, no existing description is overwritten. Enable official context or choose a fixed model/provider for more consistent output.

## The requested synopsis is shorter than expected

Token length is an instruction to the model, not a deterministic word count. Try a stronger model, reduce the number of requested fields, keep only `{synopsis}` in the template, or add a precise extra instruction.

## Template headings use the wrong language

Default headings are localized. Text typed directly into a custom template is literal and must be translated manually. Generated token content follows the selected output language.

## Categories or tags vary between runs

LLMs are probabilistic. Enable preference for existing Playnite values and local vocabulary memory. Use append carefully, set sensible maximums, and review the vocabulary periodically.

## A media source returns art for a different game

Update to the latest extension version. Current matching rejects weak titles and uses normalized aliases for edition suffixes. If the wrong result persists, report the exact Playnite title, source, platform, and candidate URL in a GitHub issue.

## No media is found even though the website has images

Check that the source is enabled for that media kind, its key is valid, and it appears in the priority overlay. Try **Load more**, relax strict quality, or select a less restrictive format. Website results and public APIs do not always expose the same assets.

## Why do 4K images appear when the final setting is 1080p?

The preset is the final output size, not a maximum source resolution. A 4K source can produce a cleaner 1080p crop. Use resolution or strict-quality priority to control automatic selection.

## Where should bugs be reported?

Use [GitHub Issues](https://github.com/Naerian/playnite-nx-metadata-ia/issues). Include the extension version, Playnite version, provider/source, game title, action used, and a concise error description. Do not publish API keys.

