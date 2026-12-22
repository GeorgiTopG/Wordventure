# Wordventure v2: fully independent customization and gender-matched wardrobes

This is the current art integration target. V1 was an unrestricted **alignment test**, not the intended shop compatibility rule. The original source images and v1 art are retained for preservation; use the v2 catalog for selectable player characters.

## New artwork
- 20 adventurer presets: male and female version of each of the 10 archetypes. The royal archetype is Prince/Princess.
- One shared chibi face foundation with 16 independently selectable hairstyles, 8 eye-color pair overlays, and 6 independent hats/head accessories, plus no hat.
- 18 clothing themes, with one male-tailored and one female-tailored variant for each (36 outfit assets in total). The original 18 outfit sprites are reused intact; the 18 counterpart sprites in v2 carry the same 512 × 768 canvas. Male-tailored kimono has clearly separate trousers.
- Original full v1 character heads remain as preservation references. The new modular presets are reinterpretations; the original signature goggles, masks and some headpieces are not included as separate accessories in this pack.

## Claude: use v2 manifest, not v1 catalog
Read [manifest.json](manifest.json). Its paths are repository-root-relative. Treat the stable gender field on each selected preset as an application/catalog value, never infer gender from hairstyle, image, name, or outfit appearance. Do not change user ownership or currency based on the new art.

### Required rendering
All layers are transparent 512 × 768. Use identical bounding boxes, same top/left/width/height in one aspect-ratio 2:3 stage. No per-layer object-fit: cover, cropping, auto-trimming, translations, or scaling. Draw aura (if supported), outfit, shared face, eyes, hair, hat (optional), then existing foreground effects. Do not layer v1 full character heads on top of the modular face. Each hair and eye overlay can be chosen independently, and all hats support both genders.

### Required gender and ownership rules
- Show 10 male and 10 female archetype presets. A selected preset supplies its gender and independently selected appearance IDs.
- The outfit catalog explicitly assigns each outfit to exactly one gender. All 18 male outfits must fit all 10 male presets. All 18 female outfits must fit all 10 female presets. No archetype restrictions, no special-case class locks.
- A male character **must not** equip or preview female-only clothing; a female character must not equip or preview male-only clothing. Filter the wardrobe to the active preview character's gender. If showing other-gender inventory, render it disabled with a clear "For male characters" or "For female characters" message.
- Check compatibility and ownership on both the client and authoritative backend for every equip operation. Reject unknown outfit IDs, mismatched gender, and unowned outfits. Never decide compatibility from display labels or filename substrings.
- Preview selection is not saved equipment. For an opposite-gender character preview, show its last compatible owned outfit or a catalog-defined available starter outfit. On confirming the character switch, ensure a valid outfit is equipped. Preserve separate saved outfits for each gender where possible. Do not remove prior purchases. Do not attach incompatible previously equipped clothes.
- The v2 legacyV1Id field maps original outfit IDs to the corresponding gender variant. Preserve previous item ownership with explicit migration; do not silently relabel, charge again, or give paid counterpart variants for free without a product-owner decision. If the restored outfit is incompatible, keep it in inventory and equip an available matching starter outfit.
- Character, hair, eye, hat and outfit purchases follow the existing shop's rules. Every new cosmetic selection updates live preview, but never changes saved appearance until Equip. A purchase unlocks the selected item; it does not auto-equip. Insufficient funds remains under the active preview until selection changes; show missing coin count; prevent duplicate purchases and negative balances.
- Do not hardcode prices or grant assumed entitlements. Default appearance is recommended art, not a purchase policy.

## Validation criteria
1. For each of the 10 male presets, all 18 male outfits render and all 18 female outfits reject. Repeat in reverse for the 10 female presets. Total 360 valid and 360 invalid pairs.
2. Every hairstyle, eye color and hat must be independently changeable without resetting retained choices. Test all hair/hat pairs and all eye colors by composing actual layers.
3. Preview and equipped character must look identical on shop, home, and profile, when using the same preset and customizations.
4. Save, reload, logout/login and confirm the exact owned/equipped IDs and gender persist. Account-level purchases and saved progression must not be changed by opening the preview.
5. The v1 all-heads/all-outfits fit matrix is archive-only; do not use it as an outfit compatibility catalog or expose it in the app.

## Scope
This is artwork, metadata and offline preview verification. It is not game code; the live shop, authorization, account persistence and equip flow still require Claude's implementation and runtime testing.
