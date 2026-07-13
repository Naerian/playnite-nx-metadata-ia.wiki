# AI providers

Metadata AI supports cloud services, local models, and custom OpenAI-compatible endpoints. Consumer subscriptions such as ChatGPT Plus, Claude Pro, or the Gemini app do not normally include API usage for third-party extensions.

## Provider comparison

| Provider | Cost model | Best use |
| --- | --- | --- |
| Groq | Free tier with limits | Fast and simple cloud starting point. |
| Gemini | Free API tier with limits | Good general quality and multilingual output. |
| OpenRouter Free | Free router with availability limits | Access to changing free models; output consistency can vary. |
| Cerebras | Free tier with limits | Fast inference where available. |
| Mistral | Free Studio mode with limits | Alternative multilingual cloud provider. |
| LM Studio | Free, local hardware | Private local use with a desktop model manager. |
| Ollama | Free, local hardware | Lightweight local service and command-line model management. |
| OpenAI | Separate API billing | Reliable structured output with supported models. |
| Claude | Separate API billing | Strong writing and instruction following. |
| OpenRouter | Free or paid by model | Broad model selection through one API. |
| Custom | Depends on endpoint | Self-hosted or compatible third-party services. |

## Normal provider setup

1. Select the provider preset.
2. Click **Apply provider**.
3. Use **Open provider page** to obtain the required key.
4. Keep the suggested endpoint unless the provider documentation requires another one.
5. Enter a valid model identifier.
6. Click **Test provider**.

The endpoint editor is an advanced setting. Normal users should use the preset endpoint. Change it only for a custom proxy, self-hosted service, or provider-specific compatibility endpoint.

## Free and local providers

Free tiers have request, token, daily, or temporary demand limits. They may slow down, reject a request, or change available models. Metadata AI keeps the test button disabled while a request runs and provides progress and cancellation feedback.

LM Studio and Ollama have no external API quota, but generation speed and quality depend on the downloaded model and your PC. Keep the local server running and ensure the model field exactly matches an available model.

## Usage and limits

The **Usage and limits** panel stores the latest quota or rate-limit information exposed by the provider. Some providers expose remaining credit, while others only return request/token headers or a link to their account dashboard. Refreshing usage may send a minimal request and consume a small amount of quota.

## Factual behavior

When official context is enabled, Metadata AI first tries to collect reliable Steam, PlayStation, Xbox, or Epic context and asks the model to translate, summarize, and normalize it. Existing Playnite metadata can also be used, normalized, or ignored.

No model is a factual database. If there is no reliable context, descriptive text may be inferred from the game name and current metadata. For the safest behavior:

- Enable official context.
- Use current metadata as context or normalize it.
- Enable strict handling for companies, ratings, and regions.
- Use fill-empty-only for sensitive fields.
- Review one-game results before batch processing.

## Output language

Generated visible text, categories, tags, and features should use the selected output language. Proper names, company names, URLs, and official rating marks such as `PEGI 16` or `ESRB Teen` are preserved.

