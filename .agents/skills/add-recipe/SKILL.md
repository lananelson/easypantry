---
name: add-recipe
description: Add an EasyPantry recipe from a URL, image, or pasted text. Use when the user wants a recipe stored in the collection.
---

## Get the recipe content

- **URL:** Fetch the page and extract its ingredients and instructions.
- **Image:** If the image is not attached, ask for it. Transcribe only visible content.
- **Text:** Use the recipe text supplied by the user.

Never fabricate instructions. If the available source contains only part of the recipe, transcribe only what it contains. Leave `## Instructions` blank or ask the user for the missing material; do not infer instructions from the title or ingredients.

## Create the recipe

1. Read `public/approved_tags.csv`.
2. Choose a unique, readable, lowercase, dash-separated slug. Remove apostrophes and special characters, and keep the slug reasonably short.
3. Create `public/recipes/<slug>/recipe.md`. Create `public/recipes/<slug>/media/` only when the recipe has media to store. Process photos may be placed directly inside the recipe flow with standard Markdown image syntax on their own line, for example `![Dough after folding](media/photo-02.jpg)`. Store every photo locally in the recipe's `media/` folder and reference it by that local path. **Do not hotlink or embed an image from a third-party website — including the source recipe's own image CDN.** Hotlinking or scraping another site's images is an anti-pattern: the URLs are unstable, frequently hotlink-protected, and are often reachable only by spoofing headers or otherwise circumventing a bot check, which is off-limits. When a recipe needs photos and none are stored locally, **ask the user to provide them** (they can save the images and drop them into the recipe's `media/` folder); do not fetch them from another site. Inline photos are rendered at that exact point in the recipe and local inline photos are excluded from the separate lead/gallery photo set. When a source provides a photographer credit, put `Credit: Name` on the line immediately after the image.
4. Use the required frontmatter and heading structure below. Recipes do not use categories; classification is handled only by approved tags.
5. Record the source in `## References`:
   - For a URL, include the source URL.
   - When a web page reprints a recipe from a cookbook, cite the original book and author as `Source:` and keep the page as `Online:`, so both the original and an accessible copy are recorded.
   - For an image or pasted text, ask where it came from when that information was not supplied, then record the cookbook, author, website, creator, or personal notes.
   - For a user-created recipe with AI-generated instructions, use `Source: Created by <GitHub username> with <Model Name>`.

## Tags and Ayurvedic characteristics

- `tags` must be `[]` or a subset of `public/approved_tags.csv`. If a useful tag is not approved, use `[]` and suggest the new tag to the user.
- `ayurvedic` is a free-form array and does not use the approved-tag list. Add relevant characteristics as appropriate, including dosha effects, digestive qualities, thermal qualities, food-combining issues, or sattvic/rajasic/tamasic qualities. It may be `[]` when there are no specific Ayurvedic considerations.

## Required format

Use only level-2 headings. Required headings, in order, are `## Ingredients`, `## Instructions`, and `## References`. Optional `## My Notes` and `## Notes` belong between Instructions and References, in that order. Preserve additional source-authored level-2 sections such as `## Make-Ahead and Storage` when they are part of the source. `## My Notes` holds only the user's own words: tweaks, memories, where they first had it. Add other text there only when the user asks for it. `## Notes` holds notes that came with the source. List ingredients as one plain list in the source's order. Do not label which component each ingredient is for — no parenthetical notes such as `(for the sauce)` or `(filling)` and no `Group:` prefixes; they add noise, and the instructions already say what goes where.

```markdown
---
title: Recipe Title
prep_time:
cook_time:
servings:
tags: []
ayurvedic: []
# Optional shared photo credit for photos stored locally in media/:
# photo_credit: Photographer Name
---

## Ingredients

- ingredient 1
- ingredient 2

## Instructions

1. Step 1
2. Step 2

## My Notes

- the user's own notes

## Notes

- notes from the source

## References

- Source: URL or Book Title
- Author: Author Name
```

## Recipe index

Do not edit `public/recipe-index.md` manually when adding or changing a recipe. The `Regenerate recipe index` GitHub Action runs on direct pushes to `main` and same-repository pull requests that change `public/recipes/**`, and can also be run manually. It executes `scripts/generate-recipe-index.sh` and commits the generated index back to the relevant branch when needed. The Pages build also regenerates the index before building, independently of the index workflow.

The local pre-commit hook may still regenerate the index during local development; that is compatible with the GitHub Action, which will make no commit when the index is already current.
