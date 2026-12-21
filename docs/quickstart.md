# Quickstart

For the first edit to this template. For a one-page website, this is all you need.

## 1. Edit the home page

Open `pages/home.md` and edit:

```md
---
title: My Site
description: Welcome!
---

Hello world!
```

## 2. Edit site settings

Open `_data/settings.json` and edit:

```json
{
  "title": "My Site",
  "description": "A great site built with 11ty",
  "url": "https://mysite.com"
}
```

## More complex websites:

See [`page.md`](page.md) for editing other pages
See [`collection.md`](collection.md) for entities/collections

## Validate

automated:
```sh
bun run check
```
build:
```sh
bun run build
```
