# All Things Movies and TV — Power Apps Case Study

A Microsoft Power Apps canvas app for browsing, searching and bookmarking
movies and TV shows, styled to follow the Ontario Design System.

> **Status:** case study / source export. This repository contains the
> unpacked Power Apps source (`PowerApp/`). It does **not** run standalone
> from GitHub: it needs a Microsoft 365 / Power Platform environment
> (originally a Microsoft 365 Developer tenant) with the app imported, plus
> OMDB API access. Whether that original tenant still exists has not been
> re-verified.

## What it does

- Gallery of movie/TV cards showing poster, title, year, genre, actors and plot
- Detail view when a card is selected (`MovieDetails` screen)
- Search powered by the OMDB API (`MovieResultScreen`)
- Bookmarks: authenticated users can add titles to a personal list and
  remove them later (`BookmarkScreen`)
- Ontario Design System look and feel: header, headings, labels, buttons,
  text fields, fonts
- Built with WCAG 2.0 Level AA accessibility in mind, as far as Power
  Platform supports out of the box

## How it was built

- **Platform:** Microsoft Power Platform — Power Apps canvas app, housed in a
  solution and source-controlled here in unpacked form
  (`PowerApp/Src/*.fx.yaml`, `PowerApp/DataSources/`, `PowerApp/Assets/`)
- **Data/API:** OMDB API via custom connectors/data sources
  (`Movietestbysearch`, `Movietestbytitle`)
- **Environment:** Microsoft 365 Developer program tenant, Power Platform
  environment and licence, to avoid OPS network limitations during
  development

## To run it again

1. Create or use a Power Platform environment you control.
2. Import/pack the `PowerApp/` source into a canvas app in that environment
   (e.g. with the Power Platform CLI `pac canvas pack`).
3. Reconnect the OMDB data sources with your own API key.
4. Share the app with the users who should be able to search and bookmark.

## Screens

`HomeScreen`, `MovieResultScreen`, `MovieDetails`, `BookmarkScreen`
(source in `PowerApp/Src/`).
