# Templates and tokens

Templates control the structure of the Playnite description. They do not control which metadata fields are applied; those rules live in **Fields**.

## HTML templates

Playnite renders HTML in game descriptions. Use paragraphs, headings, and lists to avoid a single crowded block:

```html
<p>{synopsis}</p>

<h3>Main features</h3>
{features}
```

The text you write directly into the template is literal. If you write a Spanish heading, it remains Spanish even when the AI output language is English. Default template headings are localized by the extension, but custom template headings are the user's responsibility.

Generated prose tokens are normalized into valid HTML. Multiple paragraphs are emitted as separate `<p>` elements, and line breaks inside a paragraph use `<br/>`. List-oriented tokens such as features are rendered as lists. This preserves spacing in Playnite even when a provider returns plain text with blank lines.

## Available tokens

| Token | Content |
| --- | --- |
| `{short}` | Compact one-block description. |
| `{synopsis}` | Broader synopsis; its configured length can produce multiple paragraphs. |
| `{premise}` | Narrative or conceptual starting point. |
| `{gameplay}` | Main gameplay loop and mechanics. |
| `{tone}` | Mood and presentation style. |
| `{setting}` | World, place, or period. |
| `{perspective}` | Camera or viewpoint. |
| `{playModes}` | Single-player, co-op, online, local multiplayer, PvP, and similar modes. |
| `{estimatedLength}` | Approximate playtime when sufficiently supported. |
| `{similarGames}` | Comparisons; omit this token if you do not want other games mentioned. |
| `{notes}` | Additional editorial information. |
| `{features}` | Concise feature list (all features as a single list). |
| `{feature_N}` | Single feature at 1-based index N. The table **Copy** button inserts `{feature_1}`; add `{feature_2}`, `{feature_3}`, … as needed. Unused slots are removed. |
| `{similar_game_N}` | Single similar-game name at 1-based index N. **Copy** inserts `{similar_game_1}`. When these tokens are present, Metadata AI requests several comparable titles. |
| `{recommendedFor}` | Intended player profile. |
| `{genres}` | Genre list. |
| `{tags}` | Tag list. |
| `{developers}` | Developers. |
| `{publishers}` | Publishers. |
| `{ageRatings}` | Official rating values. |
| `{regions}` | Regions. |
| `{categories}` | Category list. |

Only tokens used by the active template need to contain text for the final description. Other generated fields may still be applied to Playnite according to the **Fields** tab. Use **Copy** in the token table instead of typing placeholders by hand.

## Indexed tokens

`{feature_1}`, `{feature_2}`, `{feature_3}`, … insert a single feature at the exact position in the template. This lets you control the layout more precisely than the bulk `{features}` list — for example, placing specific features inline inside a sentence or building a custom structured block:

```html
<p><strong>{feature_1}</strong> — {feature_2} — {feature_3}</p>
```

When the template contains indexed feature tokens, the AI is instructed to populate the features array with at least that many items. Any `{feature_N}` tokens beyond the number of generated features are removed silently.

`{similar_game_1}`, `{similar_game_2}`, … work the same way for similar game names. When these tokens are present the AI returns a proper array of individual names (typically three to six comparable titles), which is more reliable than splitting the freeform `{similarGames}` text. `{similarGames}` remains available for prose-style comparisons. If you paste the table label `{feature_N}` or `{similar_game_N}` (letter N), Metadata AI treats it as the first indexed slot.

## Token length

Text tokens have independent short, medium, long, and extra-long settings. For synopsis, the extension requests approximately:

- Short: one paragraph.
- Medium: two paragraphs.
- Long: three paragraphs.
- Extra long: four or five paragraphs.

Actual length can vary by provider and model. Smaller free models may require a retry or may follow long structures less consistently.

Per-token length is an advanced setting. The normal **Length** choice provides a coherent starting point, while advanced users can tune synopsis, gameplay, notes, and other prose independently. Local LM Studio/Ollama fallback length is configured separately from the main provider.

## Saved templates and rules

The selector at the top chooses the active template. The editor supports:

- **New**: create a blank custom template with a unique name.
- **Duplicate**: copy the current template before experimenting.
- Rename by editing the template name.
- **Delete**: remove the selected template after confirmation.
- **Restore all**: replace the collection with localized defaults after confirmation; custom templates are removed.

A badge identifies **Default**, **Modified**, or **Custom** templates. Changes are stored in the settings model and become permanent when the Playnite settings dialog is saved.

Template rules live under **Advanced > Rules** and can select a template according to genre, platform, or library source. Use one condition per rule as shown by the hints, and keep a general active template as the fallback.

## Recommended synopsis-only template

```html
<p>{synopsis}</p>
```

Use a long or extra-long synopsis, an encyclopedic or gamer tone, official context, and an instruction such as: `Focus only on this game. Do not compare it with other games.`

