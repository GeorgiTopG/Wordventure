# Wordventure v3 — naturally fitted two-piece hair

**Latest integration target:** [manifest.json](manifest.json). This addresses feedback that the v2 hair looked like an oversized wig rather than naturally fitted hair. V1 and V2 are preserved as archival versions. All existing cosmetic and avatar IDs remain stable; character names, genders, outfit art, popular color options, ownership and prices are unchanged.

## What's changed
- 16 remastered hairstyles: shorter, closer scalp silhouette, naturally tapered fringe, eyes and cheeks visible, long hair flows behind the face and around the neck.
- Each hair now has TWO transparent, co-registered 512 × 768 files: hairBack and hairFront. The two pieces are a single wardrobe item with the same stable ID; neither may be moved or scaled independently.
- The headphone accessory has been reduced and aligned to the tighter hair/ear silhouette.
- Base face, eyes, 20 presets, 36 gender-tagged outfit variants and the other original v2 hat layers are unchanged.

## For Claude
Replace v2 manifest loading with v3 manifest (schemaVersion 3); hair items now contain `backFile` / `frontFile` instead of a single `file`. Render exactly in this order on the same 512 × 768 transparent stage:

1. Aura (if present)
2. Outfit including connected hands, legs, boots
3. Hair back
4. Shared face
5. Eyes
6. Hair front
7. Hat
8. Foreground effects (if present)

Render both hair pieces together to preview or equip the selected hair ID. Hair back must not be above the face, and hair front must not be below the face. The overlap creates a natural hairline without cutting the face or blocking the eyes. Do not independently transform, crop, auto-trim, or re-center either layer. Use a single shared avatar renderer on shop, home and profile. At different screen sizes scale the entire stage with the original 2:3 aspect ratio.

This revision changes art only. No new purchases, ID changes or reset of player appearance. For shop preview, outfit compatibility, secure purchases, equip behavior, accounts, migration and save rules, follow [the v2 integration guide](../v2/README.md), but **use v3 rendering and manifest**. All restrictions on male/female clothes remain unchanged. Preserve both gender-specific wardrobes and prevent incompatible preview/equip.

## Preview
See [all new hair styles](previews/hair-options.webp), [before/after comparisons](previews/before-after.webp), [male roster](previews/male-roster.webp) and [female roster](previews/female-roster.webp). These are offline artwork checks; Claude still needs to test the live app.
