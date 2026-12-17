# Prep & Plate v4: Complete Render-ready development site

## What changed
- **Generate my week** fills all 21 breakfast/lunch/dinner slots.
- **Replace** changes only the selected slot, preserving the others.
- Generates from saved recipes and supplements with TheMealDB name search when the library is small. Suggestions are randomized and category classification is approximate; repeats can occur.
- Grocery list responds to plan changes and retains manually added extras.
- Includes recipe discovery, supported website imports, mixed-fraction scaling, editing ingredient sections, saved recipes, pantry, meal-prep checklists, nutrition display from source data, backup and restore.

## Upload to GitHub and Render
1. **Back up your existing project and recipes first.** This is a complete replacement build, not an in-place migration. It stores its data under a new browser key (`prepplate-v4`), so v3 saved recipes won't automatically appear.
2. Extract the ZIP. Upload the **files inside the extracted folder**, not the ZIP, to the **root** of the GitHub repository linked to Render. Replace existing `index.html`, `app.js`, `server.py`, `render.yaml`, `requirements.txt`, `manifest.json`, `sw.js`, `icon.svg`. Remove old conflicting files if needed.
3. Commit the changes to the branch connected to Render. In Render, check **Deploys** and wait for a successful deployment. If auto-deploy is off, deploy manually.
4. Open the HTTPS site on Android. If you still see an old interface, refresh/reopen the page and check the Render deployment log.

Render Blueprint settings: Python web service, free plan, build `pip install -r requirements.txt`, start `python server.py`, health check `/health`.

## Limitations
- TheMealDB shared key 1 is for development/testing; check API terms before public production use.
- Not an internet-wide search engine. Recipe imports may fail on blocked pages; grouping depends on site markup. You can edit sections manually.
- No TikTok/Instagram video analysis, cloud account/sync, automatic macro estimation for missing data, or automatic pantry subtraction.
- Local browser storage is not private cloud storage; export backups. The deployed site has no authentication.
- The planner is random, not yet calorie-, budget-, allergy-, or macro-optimized. Verify recipe details and food safety yourself.
