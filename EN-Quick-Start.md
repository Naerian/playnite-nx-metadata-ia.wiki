# Quick start

This setup is intended to produce useful results without overwriting an existing library too aggressively.

## 1. Configure the AI provider

1. Open **Add-ons > Extension settings > Metadata AI > AI**.
2. Select a provider.
3. Click **Apply provider** to load its recommended endpoint and model.
4. Open the provider page, create an API key if needed, and paste it into **API key**.
5. Select the output language.
6. Enable official store context when you want the AI to normalize factual source material.
7. Test the provider and save the settings.

For free cloud use, start with Groq or Gemini. For private local use without external quotas, use LM Studio or Ollama.

## 2. Choose a description template

Open **Templates**, select a saved template, and adjust it with the available tokens. Playnite supports HTML descriptions, for example:

```html
<p>{synopsis}</p>
{features}
```

If you only want a description, a long synopsis is usually clearer than combining several overlapping summary tokens.

## 3. Review field behavior

Open **Fields** and decide what happens for every field:

- **Skip**: do not generate or apply the field.
- **Fill empty only**: preserve an existing value.
- **Append**: keep current list entries and add normalized new entries.
- **Overwrite**: replace the current field.

Keep developers and publishers limited to one item unless you explicitly want collaborators or secondary companies. Use strict company, age-rating, and region handling to reduce uncertain values.

## 4. Try one game

Right-click a game and choose **Metadata AI > Generate and review AI metadata**. Review the generated data in Playnite's edit workflow before saving it.

Use **Generate and apply AI metadata** only when you are comfortable with your field rules.

## 5. Configure media separately

In **Media**, enable covers, icons, and backgrounds independently. Activate the sources you want and arrange a separate priority for each media type.

For one game, Metadata AI shows a candidate picker. For several games, it automatically selects the best valid candidate according to your source, matching, format, resolution, crop, and quality settings.

## Recommended first configuration

- Official context: enabled.
- Strict companies, ratings, and regions: enabled.
- Developers: maximum 1, fill empty only.
- Publishers: maximum 1, fill empty only.
- Tags: 8 to 10, append.
- Features: 6 to 8, append.
- Categories: append and prefer existing values.
- Regions: disabled unless needed.
- Age ratings: disabled or strict/fill-empty-only.

