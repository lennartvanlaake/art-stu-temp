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
  "title": "MyTitle",
  "description": "MyDescription",
}
```

## 3. Edit the layout (OPTIONAL)

Open `_includes/layouts/page.tsx` and make your changes. NB: this will apply to ALL pages. Home content should go in `home.md`. 

## 4. Edit the CSS (OPTIONAL)

Open `_includes/layouts/page.css` and make your changes. See [`styling.md`](styling.md) for more on styling.


## 5. Validate

Automated check + build:
```sh
bun run check
```

## More complex websites:

See [`page.md`](page.md) for editing other pages
See [`collection.md`](collection.md) for entities/collections

