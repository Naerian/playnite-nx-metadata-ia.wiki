# Fields, rules, and vocabulary

Every field has independent generation, apply, and maximum-item controls. This is the main protection against unwanted library changes.

## Apply modes

| Mode | Behavior |
| --- | --- |
| Skip | The field is not applied. |
| Fill empty only | Existing Playnite data is preserved. |
| Append | Existing list entries remain and new normalized terms are added. |
| Overwrite | Existing content is replaced with the generated result. |

Append is relevant to list fields. Descriptions and sorting names normally use fill-empty-only or overwrite.

## Sensitive factual fields

Developers and publishers should represent the principal companies first. With a maximum of one, Metadata AI asks for the primary developer or publisher. Higher limits allow collaborating, supervising, or secondary companies when supported by context.

Strict mode avoids creating companies, age ratings, or regions when confidence is low. It cannot turn an LLM into an authoritative database, so validated sources and manual review remain preferable for critical accuracy.

## Consistent list fields

Tags, categories, genres, and features can become fragmented when equivalent terms are written differently. Metadata AI provides three controls:

- Prefer values that already exist in Playnite.
- Use a local vocabulary memory per output language.
- Apply blacklists and optional tag/category prefixes.

Vocabulary memory learns previously accepted terms and asks later generations to prefer them. It helps avoid variants such as `Shooter`, `Shooting`, and `Shooting game` in the same language.

The vocabulary can be reviewed and edited in settings. Keep distinct vocabularies for different output languages.

## Language policy

- Generated visible prose uses the output language.
- Categories, tags, genres, and features are translated or normalized into that language.
- Proper names and company names are preserved.
- URLs remain unchanged.
- Official rating brands remain unchanged.

## Sorting names

Sorting names can group series and order sequels using a stable base title plus a numeric sequence where the title provides enough evidence. Review unusual spin-offs, remakes, subtitles, and anthology naming manually.

## Links

The extension can add useful game links when supported by the available context, such as an official website, official community/Discord page, or store page. Use fill-empty-only or append to preserve manually curated links.

