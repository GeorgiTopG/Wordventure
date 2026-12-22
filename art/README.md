# Current avatar pack — V4

Use [the V4 guide](v4/README.md) and [catalog](v4/manifest.json). V4 replaces V3 hair and updates male accessory eligibility. Older notes below are archival.

---

# Wordventure — current avatar integration: V3

**Use [v3/README.md](v3/README.md) and [v3/manifest.json](v3/manifest.json) for the latest artwork.**

V3 fixes the wig-like hair fit: each of the 16 hairstyles now uses a naturally tapered front fringe and separate backing behind the face. The 20 male/female presets, 36 gender-specific outfits, independent eyes, and other hats remain unchanged; headphone placement is refined. All IDs, purchases and gender rules are preserved.

Latest visual comparisons: [before/after](v3/previews/before-after.webp) · [all hairstyles](v3/previews/hair-options.webp) · [male roster](v3/previews/male-roster.webp) · [female roster](v3/previews/female-roster.webp).

---

## Archived v2 and v1 art notes (v3 supersedes their renderer)

# Wordventure — current avatar integration

**Use [v2/README.md](v2/README.md) and [v2/manifest.json](v2/manifest.json) for the new game integration.**

V2 now includes ten male and ten female adventurers, independent hair/eyes/hats, and 18 male plus 18 female outfits. Outfit gender compatibility is mandatory; the old mixed-gender fit previews below are archival geometry tests only.

New preview galleries: [Male roster](v2/previews/male-roster.webp) · [Female roster](v2/previews/female-roster.webp) · [Male wardrobe](v2/previews/male-wardrobe.webp) · [Female wardrobe](v2/previews/female-wardrobe.webp).

---

## Archived v1 handoff (do not use its outfit compatibility rule)

# Wordventure — Avatar art and Claude integration handoff

The original character and wardrobe artwork is preserved byte-for-byte in [reference/original-character-roster.webp](reference/original-character-roster.webp) and [reference/original-wardrobe.webp](reference/original-wardrobe.webp). These are reference sheets, not transparent in-game layers: the original sheet has a baked checkerboard.

## New avatar rig
The v1 assets are original-reference-inspired redraws, not exact pixel copies. The ten familiar characters retain recognizable hairstyles, headpieces, colors and expressions. All eighteen wardrobe designs now include a fully connected body, hands, legs, and footwear. No independent shoe layer is needed.

- [manifest.json](v1/manifest.json): catalog of 10 heads and 18 outfit sprites with shared coordinate space.
- [heads](v1/heads): transparent head sprites; includes face, hair, original character headpiece where applicable.
- [outfits](v1/outfits): transparent full neck-down outfit sprites, including shoes.
- [outfit-fit-check.webp](v1/previews/outfit-fit-check.webp): rendered sample combinations, showing representative pairings across all 18 clothing items.
- All runtime WebP sprites are 512 × 768 with alpha. Neck center x=256. Outfit neck begins around y=315; head neck bottom is y=340, overlapping the outfit. Target sole baseline y=710. Minor art silhouette/outline variations are intentional.

## Integration instructions for Claude

This is an art-only change. Do not overwrite or replace working application code with this branch. Integrate it into the current application, which may be newer than the HTML snapshot on GitHub.

1. Copy the full art/v1 folder into the app's public asset location if needed. Use a single reusable avatar renderer for shop preview, equipped character, home, profile, and inventory. Scale **the entire 512:768 stage** as one object (aspect ratio 2:3), not its layers individually.
2. Position both transparent images at x=0, y=0, width=100%, height=100% in exactly the same stage. Render outfit first, head above. No crop, object-fit: cover, auto-trimming, independent scale, margins, or extra offsets. Render aura behind the avatar and pets beside it. Store relative assets as manifest paths, not base64 data embedded in HTML.
3. Treat each head as a character identity and each outfit as independent equipment. Existing character names/prices/ownership are authoritative. The suggested outfit field is visual guidance only. Map old persistent IDs to these stable art IDs without altering anyone's purchases. Use the user's previously owned/selected outfit or an appropriate default if there is none.
4. The v1 heads have their eyes, hair, and signature hats/headphones baked in. Do not stack old unaligned hair, eyes or hat sprites on them. Keep those original cosmetics and ownership data intact, but only offer equip where a fully compatible layer or alternate head is ready. Future supported overlay/variant assets need per-head compatibility and the same rig canvas. Original pets, banners and auras remain reference art; convert to transparent, independently anchored sprites before replacing their current implementation.
5. The shop must maintain independent draft preview and equipped state. Clicking a character/outfit updates preview immediately. Purchase or Equip controls appear directly beneath the preview. 'Missing X coins' belongs only to the currently selected item and remains until selecting another item or the balance changes. A successful purchase must persist ownership without equipping automatically; then show Equip. Equipped items show Equipped. A preview must never overwrite saved equipment, and cancel/back restores the equipped avatar.
6. Characters, wardrobe (outfits and compatible customization), effects, and owned inventory belong in the unified shop. Preview every cosmetic before spending coins.
7. For accounts, inventory, avatar state and learning progress, use authenticated user-scoped persistent storage and secure server-authoritative currency transactions. Do not hardcode a new balance, price, level or item entitlement. Preserve existing local data during migration.

## Acceptance checks
- Draw all 10 heads on each of the 18 outfits on the same stage (180 combinations) with append-only asset IDs; test at mobile and desktop sizes and on dark/light backgrounds. No floating shoes, disconnected necks, unwanted checkerboard, or different scale between shop and profile.
- Preview a locked item with insufficient coins, switch selection, verify only the new selected item displays missing coins.
- Buy an item with sufficient coins, verify ownership is saved; equip it, reload/log out/log in, verify restored avatar and coin balance. Reject duplicate purchase and negative balance.
- Switching character heads must retain an already selected compatible outfit. Switching outfits must retain head and player identity.
- Existing assets for eyes, hair, hats, auras, banners, and pets must not disappear from inventory or corrupt saved state. Do not advertise standalone swap compatibility until the assets are ready.

## Creative direction
Maintain the original chibi fantasy RPG look, deep midnight navy surfaces, gold highlights, readable type, restrained magical effects, and illustrated learning categories. Preserve user data and gameplay; make the shop and lesson experience clear and responsive. Learn categories should include vegetables, fruits, city & streets, travel, food, animals, clothing, numbers/colors, family, greetings, and conversations. Adventure remains the guided path.

## Scope
This pack supplies character and outfit artwork plus the manifest and visual checks. It does not implement the renderer, authentication, payment/purchase logic, learning system, or complete modular hair/eye/hat/effect compatibility. Claude owns integration and testing in the actual game.
