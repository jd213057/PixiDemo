Pixi.js Upgrade Plan (5.x → 8.x)

This document outlines a cautious, step-by-step approach for upgrading Pixi.js from 5.x to 8.x.

1) Inventory and tests
   - Identify all direct uses of `PIXI` in `static/` and `main.js`.
   - Run the app and note failing features (rendering, loaders, filters, interaction).

2) Upgrade path
   - Upgrade to Pixi 6 first, fix API changes.
   - Then upgrade to Pixi 7, address additional breaking changes.
   - Finally upgrade to Pixi 8 and finish migration.

3) Common breaking areas
   - `PIXI.Application` constructor options and default renderer behavior.
   - Loader: `PIXI.Loader` usage differences and resource handling.
   - Changes to how textures/sprites are created and baseTexture handling.
   - Plugins and filters (many filters moved to separate packages).
   - Interaction/Pointer events behavior changes.

4) Practical steps
   - Create a feature branch per major upgrade (e.g., `upgrade/pixi-6`, `upgrade/pixi-7`, ...).
   - Replace `static/pixi.js` with the new package build or use a bundler (recommended).
   - Run visual smoke tests after each bump and fix errors.
   - Keep legacy files (e.g., `pixi-legacy.js`) until migration finished.

5) Tests & Validation
   - Manual playthrough of levels and UI interactions.
   - Check console for deprecation/errors.
   - If you have automated or visual tests, run them between steps.

6) Rollback plan
   - Keep tags/commits before each major upgrade.
   - If critical regressions occur, revert to last known-good tag/branch.

Notes:
- Full migration will require manual code edits. I can start the `pixi-6` upgrade and fix straightforward API changes if you want.
