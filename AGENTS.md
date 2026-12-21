# Intro

- Template for building CMS-enabled websites. Uses 11ty, TSX, Sveltia and Alpine.JS
- `docs/example_site` = example site

# Stack

## 11ty
- filesystem based: pages go in `/pages`, (for example: pets go in `/pets`)
- each entity has an .md file. `pages/home.md` = homepage. (for example: `pets/rex.md` is a pet called rex)
- `*.11tydata.js` has config per collection
- Templates/layouts are in `_includes`. Note the `_`.
- Build output is in `_site`.
- IMPORTANT: We use `tsx` but we do NOT use React. Use `html(content)` instead of `dangerouslySetInnerHtml`. No React-style client side logic - just html.

## Sveltia
- CMS to edit the `.md` files
- Config does NOT live in `/admin/config.yml`. See `/admin/config.ts` instead. 
- IMPORTANT: Sveltia config must always be in sync with 11ty! See `docs/collection.md` 

## Alpine.JS
- For frontend-reactivity. See `docs/alpine.md` if needed
- IMPORANT: Use `html()` to prevent alpine props from being escaped.

# What to read next

- Only read the docs you need. 

| Task | Starter |
|---|---|
| Start new project | `quickstart.md` |
| Create/edit page | `page.md` |
| Create/edit entity/collection | `collection.md` |

# Check 

- After edits - check using `bun run check`
