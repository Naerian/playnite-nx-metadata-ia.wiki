# Overview and installation

Metadata AI helps make a Playnite library consistent when its games come from different stores, emulators, launchers, and manual entries. It can normalize descriptions and lists, translate visible generated text, fill selected gaps, create useful sorting names, and find covers, icons, and backgrounds.

## What it can manage

- HTML descriptions built from reusable templates.
- Genres, tags, features, categories, developers, publishers, age ratings, and regions.
- Sorting names for series and sequels.
- Relevant game links.
- Covers, icons, and backgrounds from configurable sources.
- Automatic processing of newly imported games.
- Per-field rules for skipping, filling empty values, appending, or overwriting.

Metadata AI does **not** generate AI artwork. Images are downloaded from configured media sources. Logos, trailers, microtrailers, and theme-specific extra media are better handled by Extra Metadata Loader.

## Installation from Playnite

1. Open Playnite.
2. Go to **Add-ons > Browse**.
3. Search for **Metadata AI**.
4. Install the extension and restart Playnite if requested.

You can also use the direct installation URI:

`playnite://playnite/installaddon/MetaDataIAPlugin_2f42c46c-9e3f-48cb-99b6-7f41f12d9b83`

## Installation from GitHub

1. Download the `.pext` file from the [latest release](https://github.com/Naerian/playnite-nx-metadata-ia/releases/latest).
2. Open the downloaded package.
3. Confirm installation in Playnite.

## Before the first run

At minimum, configure an AI provider in **Add-ons > Extension settings > Metadata AI > AI**. Media generation is independent: enable only the sources and media types you want in the **Media** tab.

Start with one game and use **Generate and review AI metadata**. This lets you check the provider output and field rules before processing a larger selection.

Next: [Quick start](EN-Quick-Start)

