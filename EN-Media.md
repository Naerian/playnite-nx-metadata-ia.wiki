# Media

Metadata AI fetches existing artwork; it does not create AI images. Covers, icons, and backgrounds are configured independently. Enable sources and enter credentials on the **Sources** tab; **Media** controls what to download and how to process it.

## Sources

| Source | Credentials | Typical assets |
| --- | --- | --- |
| Origin library integration | Depends on the Playnite library plugin | Media or factual context exposed by the integration that imported the game. |
| Steam CDN public assets | None | Covers, icons, and hero backgrounds. |
| Steam screenshots | None | Alternative backgrounds. |
| PlayStation Store | None | Store covers and backgrounds. |
| Xbox Store | None | Store covers and backgrounds. |
| Epic Store | None | Store covers and backgrounds. |
| SteamGridDB | API key | Community covers, icons, and heroes. |
| RAWG | API key | Main images and screenshots. |
| Wallhaven | None | Optional SFW, 16:9 background fallback. |
| ScreenScraper | ScreenScraper account and developer API credentials | Covers, icons, screenshots, fan art and other artwork, especially useful for emulated and retro games. |
| Giant Bomb | API key | Covers and promotional/background artwork, useful for obscure, delisted, or standalone mod games. |
| MobyGames | API key | Covers and historical screenshots. |
| IGDB | Twitch Client ID and Client Secret | Covers, artworks, and screenshots. |

If an enabled credential-based source has no key, it is skipped. ScreenScraper needs both the account credentials and the developer credentials issued for its API; Metadata AI does not include a shared developer key. Store pages can change, be region-dependent, or reject automated access; the next configured source is then used.

Wallhaven searches only SFW 16:9 wallpapers. It first uses the selected background resolution as a filter and, when no exact result exists, retries without a minimum resolution so fullscreen artwork remains available for review.

Each source appears as a collapsed panel with a status badge. Open only the source you need to configure. Test progress and the final result are displayed inside that source panel, so they remain visible even in a long list. A successful connection with no candidates means that the source responded but the test game did not match the current criteria.

Origin integrations can be enabled for media, AI context, and strict factual metadata. Metadata AI detects compatible Playnite library plugins and lets you disable individual integrations without affecting the library itself.

## Source priority

Set a different ordered source list for covers, icons, and backgrounds. The overlay only shows enabled sources. In automatic batch mode, Metadata AI follows that order and falls back when a source has no reliable candidate.

Matching rejects weak title results rather than applying artwork from a different game. Title aliases remove common edition suffixes such as `(Classic)` or platform/store qualifiers without hardcoding individual games.

## Manual and automatic workflows

- One game: candidates are shown in a picker. Each media tab has its own editable search query and a **Candidate resolution** filter. The filter only controls what is shown: output crop, resizing, and format always follow the saved global media settings. Exact resolutions are validated from the real image; if the requested resolution is unavailable, the picker switches to the closest supported resolution, or to **All resolutions** when there is no matching supported preset. The query starts from the game title after applying the excluded terms configured for that media type, but can be refined manually before pressing **Search**. You can instead paste a direct HTTP or HTTPS image URL and press **Preview URL**, or choose an image file from the device. Metadata AI validates the image, selects it automatically, and applies the usual crop, resizing and output rules. **Restore candidates** returns to the candidates already loaded from the configured sources. Use the **Grid** or **List** toggle to choose the most convenient view; the choice is remembered. Source badges, real dimensions, style, and official/community status make candidates easier to compare.
- Multiple games or automatic import: the extension selects candidates according to the configured rules without opening a picker for every game.

Use **Load more** to request another page of candidates when a source supports pagination.

Under **Media > Downloads**, covers, icons, and backgrounds have independent download switches, apply modes, output formats, excluded search terms, and source-priority controls. **Search all media** runs all enabled media kinds together. **Media > Quality** contains ranking, crop, compression, safety, and repair settings.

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
- SteamGridDB must be enabled with a valid API key under **Sources**.
- **Enable optional logo search and storage for Extra Metadata Loader** must be enabled under **Media > Downloads**.

The game context menu then includes **Find logo for Extra Metadata Loader**. The selected logo is downloaded to `ExtraMetadata/games`, and Metadata AI asks Extra Metadata Loader to refresh compatible themes. Logos are not AI-generated and are not included in automatic cover/icon/background batches.

## Cropping

Cover and background crop origins determine which part of a source image is preserved when its aspect ratio differs from the target. Common options include center, top, bottom, left, and right. The manual background picker also exposes the crop setting with a label and explanation.

## Missing or broken candidates

Metadata AI validates remote media before application and skips missing/404 URLs. A failed source should fall through to the next source in automatic mode. If no reliable image exists, the game remains unchanged and the batch summary explains the failure.

The library audit can report missing files, unreadable images, nearly blank assets, and low resolution. Media can be protected so selective repair reports the issue but never replaces that game field until it is unlocked.

