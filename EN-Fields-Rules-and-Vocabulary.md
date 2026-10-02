# Fields, rules, and vocabulary

Every row under **Library > Fields** has independent generation, apply, and maximum-item controls. This is the main protection against unwanted library changes. **Set all fields** applies one mode to all rows as a starting point; individual rows can then be adjusted.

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

Tags, categories, genres, features, and age ratings can become fragmented when equivalent terms are written differently. Metadata AI provides several controls:

- **Prefer existing Playnite values**: available for genres, tags, features, categories, and age ratings. When enabled, only values that already exist in the Playnite database are applied; new terms are never created for that field.
- **Automatic cleanup and reuse**: when organizing genres, tags, or features, store brand prefixes (for example Steam) and technical noise are stripped, and spellings already in Playnite are reused when they match the same concept (same normalized key). This does not guarantee identical wording across models or languages, but it reduces fragmentation when filling a library.
- Use a local vocabulary memory per output language.
- Apply blacklists and optional tag/category prefixes.

Vocabulary memory learns previously accepted terms and asks later generations to prefer them. It helps avoid variants such as `Shooter`, `Shooting`, and `Shooting game` in the same language.

The vocabulary can be reviewed and edited under **Advanced > Rules**. It is intentionally hidden from the normal workflow because most users only need the automatic behavior. Keep distinct vocabularies for different output languages.

## Language policy

- Generated visible prose uses the output language.
- Categories, tags, genres, and features are translated or normalized into that language.
- Proper names and company names are preserved.
- URLs remain unchanged.
- Official rating brands remain unchanged.

## Series and sorting names

When **Series** or **Sorting name** is requested, Metadata AI can use IGDB as a structured factual source. Configure the IGDB/Twitch Client ID and Client Secret under **Sources**. The lookup matches title, release year, and alternative names, then inspects collections or franchises and their principal base-game releases.

Sorting positions follow the real chronological sequence returned by IGDB, not only the games currently present in the Playnite library. If the library contains entries 2 and 5 of a longer series, their sorting names can retain positions 2 and 5 instead of being renumbered 1 and 2.

The extension does not hardcode individual series and does not invent a position when the evidence is ambiguous. Spin-offs, remakes, expansions, editions, and anthology entries are excluded or left for review when they cannot be placed safely. Existing values are preserved according to the apply mode, and batch results explain whether IGDB was not configured, found no reliable title/group, or could not determine an order.

The **Field accuracy notes** panel summarizes fields that benefit from strict limits or factual verification. Use **Fill empty only** for a curated library and preview uncertain series changes before applying them.

## Links

The extension can add useful game links when supported by the available context, such as an official website, official community/Discord page, or store page. Use fill-empty-only or append to preserve manually curated links.

