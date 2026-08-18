# Quick start

This setup is intended to produce useful results without overwriting an existing library too aggressively.

On a new installation, the setup assistant provides safe starting profiles. Finishing the assistant only saves settings; it never edits games. You can reopen it later from **Advanced > Maintenance**.

## 1. Configure the AI provider

1. Open **Add-ons > Extension settings > Metadata AI > AI**.
2. Select a provider.
3. Click **Apply provider** to load its recommended endpoint and model. Applying the same provider preserves a custom model; changing provider selects a compatible default.
4. Open the provider page, create an API key if needed, and paste it into **API key**.
5. Choose a model from the editable list. Use **Refresh models** if the account or local server changed; a manually entered value is preserved even if it is not returned by the provider.
6. Select the output language.
7. Enable official store context when you want the AI to normalize factual source material.
8. Test the provider and save the settings.

For free cloud use, start with Groq or Gemini. For private local use without external quotas, use LM Studio or Ollama.

## 2. Choose a description template

Open **Templates**, select a saved template, and adjust it with the available tokens. The token table includes a **Copy** button for each token. Indexed rows copy `{feature_1}` or `{similar_game_1}`; add `{feature_2}`, `{similar_game_2}`, and so on as needed. You can create, duplicate, rename, delete, or restore templates; the status badge identifies default, modified, and custom entries. Playnite supports HTML descriptions, for example:

```html
<p>{synopsis}</p>
{features}
```

If you only want a description, a long synopsis is usually clearer than combining several overlapping summary tokens. After you change a template, set **Description** to **Overwrite** (or clear the current text) if the field is **Fill empty only**; otherwise Playnite keeps the existing description.

## 3. Review field behavior

Open **Library > Fields** and decide what happens for every field. **Set all fields** applies one mode to every row before you fine-tune exceptions:

- **Skip**: do not generate or apply the field.
- **Fill empty only**: preserve an existing value.
- **Append**: keep current list entries and add normalized new entries.
- **Overwrite**: replace the current field.

Keep developers and publishers limited to one item unless you explicitly want collaborators or secondary companies. Use strict company, age-rating, and region handling to reduce uncertain values.

## 4. Try one game

Right-click a game and choose **Metadata AI > Preview and choose Metadata AI changes**. The preview marks changes as recommended, review, or safer to keep, but the final choice remains yours. It can also preview cover, icon, and background candidates for one game.

Previewing may consume provider quota, but it does not write to the library. Applying the selected result reuses the generated data without calling the provider again.

## 5. Configure media separately

In **Media**, enable covers, icons, and backgrounds independently. Configure credentials and tests under the top-level **Sources** tab, apply modes and formats under **Media > Downloads**, and selection rules under **Media > Quality**. Use **Search all media** when the same operation should cover every enabled media kind.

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

