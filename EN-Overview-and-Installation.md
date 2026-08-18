# Overview and installation

Metadata AI helps make a Playnite library consistent when its games come from different stores, emulators, launchers, and manual entries. It can normalize descriptions and lists, translate visible generated text, fill selected gaps, create useful sorting names, and find covers, icons, and backgrounds.

## What it can manage

- HTML descriptions built from reusable templates.
- Genres, tags, features, categories, developers, publishers, age ratings, and regions.
- Series assignment and sorting names backed by structured IGDB data when available.
- Relevant game links.
- Covers, icons, and backgrounds from configurable sources.
- Automatic processing of newly imported games.
- Per-field rules for skipping, filling empty values, appending, or overwriting.
- Change simulation, provenance, history, recovery, and library auditing.

Metadata AI does **not** generate AI artwork. Covers, icons, backgrounds, and optional transparent logos are downloaded from configured media sources. Logo support integrates with Extra Metadata Loader; trailers, microtrailers, and other theme-specific media remain the responsibility of that extension.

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

The first-time setup assistant can choose a safe profile, output language, AI provider, and enabled fields without modifying any game. Existing installations keep their current settings and can reopen the assistant from **Advanced > Maintenance**.

The settings window is organized into **Overview**, **AI**, **Templates**, **Sources**, **Media**, **Library**, **Advanced**, and **About**. At minimum, configure an AI provider in **AI**. Media generation is independent: enable sources in **Sources** and the media types you want in **Media**.

Start with one game and use **Preview and choose Metadata AI changes**. It shows current and proposed values without writing them, and lets you apply only selected changes.

Next: [Quick start](EN-Quick-Start)

