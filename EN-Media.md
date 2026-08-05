# Media

Metadata AI fetches existing artwork; it does not create AI images. Covers, icons, and backgrounds are configured independently.

## Sources

| Source | Credentials | Typical assets |
| --- | --- | --- |
| Origin library integration | Depends on the Playnite library plugin | Media or factual context exposed by the integration that imported the game. |
| Steam public assets | None | Covers, icons, and hero backgrounds. |
| Steam screenshots | None | Alternative backgrounds. |
| PlayStation Store | None | Store covers and backgrounds. |
| Xbox Store | None | Store covers and backgrounds. |
| Epic Store | None | Store covers and backgrounds. |
| SteamGridDB | API key | Community covers, icons, and heroes. |
| RAWG | API key | Main images and screenshots. |
| MobyGames | API key | Covers and historical screenshots. |
| IGDB | Twitch Client ID and Client Secret | Covers, artworks, and screenshots. |

If an enabled credential-based source has no key, it is skipped. Store pages can change, be region-dependent, or reject automated access; the next configured source is then used.

Each source appears as a collapsed panel with a status badge. Open only the source you need to configure. Test progress and the final result are displayed inside that source panel, so they remain visible even in a long list. A successful connection with no candidates means that the source responded but the test game did not match the current criteria.

Origin integrations can be enabled for media, AI context, and strict factual metadata. Metadata AI detects compatible Playnite library plugins and lets you disable individual integrations without affecting the library itself.

## Source priority

Set a different ordered source list for covers, icons, and backgrounds. The overlay only shows enabled sources. In automatic batch mode, Metadata AI follows that order and falls back when a source has no reliable candidate.

Matching rejects weak title results rather than applying artwork from a different game. Title aliases remove common edition suffixes such as `(Classic)` or platform/store qualifiers without hardcoding individual games.

## Manual and automatic workflows

- One game: candidates are shown in a picker. Click a tile to select it, inspect origin and resolution, optionally open it in a browser, then apply all chosen changes once.
- Multiple games or automatic import: the extension selects candidates according to the configured rules without opening a picker for every game.

Use **Load more** to request another page of candidates when a source supports pagination.

Under **Media > Downloads**, covers, icons, and backgrounds have independent download switches, apply modes, output formats, and source-priority controls. **Search all media** runs all enabled media kinds together. **Media > Quality** contains ranking, crop, compression, safety, and repair settings.

## Formats and final size

Cover presets include original, Playnite-defined dimensions, vertical, square, and horizontal/banner formats. Using **Defined by Playnite** follows Playnite's configured cover ratio and dimensions.

Background presets include original, Steam hero, Full HD, QHD, and 4K. The selected value describes the **final stored image**, not a strict search filter. A 4K source can be resized to 1080p, and a smaller source may be upscaled unless strict quality is enabled.

## Automatic priority and quality

- Source priority favors the first valid source.
- Resolution priority favors candidates with more usable pixels for the requested crop.
- Strict quality rejects candidates that would require upscaling after crop.

JPEG quality controls compression and disk usage without changing the final dimensions.

## Extra Metadata Loader logos

Metadata AI can optionally search SteamGridDB for transparent logos and store them for Extra Metadata Loader. Requirements:

- Extra Metadata Loader must be installed.
- SteamGridDB must be enabled with a valid API key under **Media > Sources**.
- **Enable optional logo search and storage for Extra Metadata Loader** must be enabled under **Media > Downloads**.

The game context menu then includes **Find logo for Extra Metadata Loader**. The selected logo is downloaded to `ExtraMetadata/games`, and Metadata AI asks Extra Metadata Loader to refresh compatible themes. Logos are not AI-generated and are not included in automatic cover/icon/background batches.

## Cropping

Cover and background crop origins determine which part of a source image is preserved when its aspect ratio differs from the target. Common options include center, top, bottom, left, and right. The manual background picker also exposes the crop setting with a label and explanation.

## Missing or broken candidates

Metadata AI validates remote media before application and skips missing/404 URLs. A failed source should fall through to the next source in automatic mode. If no reliable image exists, the game remains unchanged and the batch summary explains the failure.

The library audit can report missing files, unreadable images, nearly blank assets, and low resolution. Media can be protected so selective repair reports the issue but never replaces that game field until it is unlocked.

