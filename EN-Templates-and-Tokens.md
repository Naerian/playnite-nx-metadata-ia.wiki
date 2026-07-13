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
| `{features}` | Concise feature list. |
| `{recommendedFor}` | Intended player profile. |
| `{genres}` | Genre list. |
| `{tags}` | Tag list. |
| `{developers}` | Developers. |
| `{publishers}` | Publishers. |
| `{ageRatings}` | Official rating values. |
| `{regions}` | Regions. |
| `{categories}` | Category list. |

Only tokens used by the active template need to contain text for the final description. Other generated fields may still be applied to Playnite according to the **Fields** tab.

## Token length

Text tokens have independent short, medium, long, and extra-long settings. For synopsis, the extension requests approximately:

- Short: one paragraph.
- Medium: two paragraphs.
- Long: three paragraphs.
- Extra long: four or five paragraphs.

Actual length can vary by provider and model. Smaller free models may require a retry or may follow long structures less consistently.

## Saved templates and rules

You can save several templates and restore defaults. Template rules can select a template according to genre, platform, or library source. Use one condition per rule as shown by the hints in the settings panel, and keep a general active template as the fallback.

## Recommended synopsis-only template

```html
<p>{synopsis}</p>
```

Use a long or extra-long synopsis, an encyclopedic or gamer tone, official context, and an instruction such as: `Focus only on this game. Do not compare it with other games.`

