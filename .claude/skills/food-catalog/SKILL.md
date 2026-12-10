---
name: food-catalog
description: Change mma-performance-coach's ingredient catalog (backend/app/data/ingredients.json) from the official USDA SR Legacy export with tools/import_usda.py, including dietary-restriction tags, roles and cost tiers, and keep nutrition tests and docs in step. Use when asked to add or remove a food, fix a nutrient value, or change which foods an exclusion (e.g. gluten, dairy, legumes) removes.
---

# Change the food catalog

Nutrient values are USDA data, never typed by hand. Names, restriction tags, roles and cost tiers
are the app's editorial metadata: not allergy certifications, prices or cultural claims.

1. **Get the official file.** The user downloads the USDA SR Legacy CSV ZIP from FoodData
   Central; the tool runs with no network access.
2. **Edit `SELECTION` in `backend/tools/import_usda.py`:** `(fdc_id, id, display name, role,
   [restriction tags], cost tier)`. Reuse existing tag names (`gluten`, `wheat`, `milk`, `egg`,
   `fish`, `soy`, `legumes`, ...) so `dietary.py` exclusions keep working; adding a new tag means
   adding it to the exclusion logic and its tests.
3. **Regenerate:** `cd backend && python tools/import_usda.py path/to/official.zip`, then review
   the diff of `app/data/ingredients.json`: only the foods you meant to change should move.
4. **Tests:** run the backend suite; nutrition tests (`test_nutrition_v2.py` and the phase tests)
   check totals, exclusions and integrity. A failing macro total is a real change in the meal
   plans: check it, do not loosen tolerances.
5. **Docs:** docs/SOURCES.md nutrition section (the release, date and food count),
   docs/METHODOLOGY.md if the composition rules change, CHANGELOG.md. Keep the "not dietary
   advice" wording.
6. Run the `verify` skill.
