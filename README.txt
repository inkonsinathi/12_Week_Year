12 WEEK YEAR PWA v4 — FLEXIBLE CYCLES + WEIGHTED SCORING
=====================================

WHAT CHANGED
- Added a Manage tab for cycle configuration.
- Current cycle priorities can be edited without changing HTML.
- New cycles can copy the previous priorities or start blank.
- Starting a new cycle automatically archives the current active cycle.
- Archived cycles remain read-only and keep their original results.
- Compare now uses the selected cycle and the immediately previous cycle.
- Existing Year 1 / Year 2 local data keys remain unchanged.
- Added proper PWA icons and bumped offline cache to v3.

SAFE UPDATE PROCEDURE
1. In the currently installed app, tap Export data and save the JSON backup.
2. In GitHub repository 12_Week_Year, upload/replace index.html, manifest.webmanifest, sw.js, and the icons folder from this package.
3. Commit the changes to main.
4. Wait for GitHub Pages to redeploy.
5. Open the installed app while online once, then close and reopen it.
6. Your current local progress should remain because the storage keys were preserved.

HOW TO START A FUTURE CYCLE
1. Open Manage.
2. Tap New Cycle.
3. Enter the cycle name and start date.
4. Choose whether to copy the current priorities or start blank.
5. Edit/add/remove goals in Manage.
6. Set the weekly fitness target to 0 if you do not want fitness tracked in that cycle.

IMPORTANT
Do not clear Chrome site data for the GitHub Pages address unless you have exported a backup first.

V4 WEIGHTED SCORING
-------------------
Year 2 scoring weights:
- UNICEF Innocenti Units: 25%
- EUCLID Academic Program: 15%
- Infonex Proposals: 10%
- Professional Courses: 10%
- House Finishing: 10%
- Workout: 10%
- New Consultancy Secured: 10%
- Books: 10%

The overall score is now a weighted score rather than an item-count average. Goal weights and the Workout weight can be adjusted from Manage for future cycles. The Manage tab shows the total configured scoring weight and flags it when it is not 100%.

Existing local progress is preserved. V4 migrates older v3 cycle configurations by adding these weights when they are missing.

V5 PHOTO APP ICON
-----------------
This version keeps the weighted-scoring PWA and uses the profile photograph
already embedded in index.html as the installed app icon.

Updated:
- icons/icon-16.png through icon-512.png
- manifest.webmanifest
- index.html icon references
- sw.js cache version (v5-photo-icon)

To update the installed app:
1. Upload/replace these files in the GitHub repository and commit to main.
2. Wait for GitHub Pages deployment to complete.
3. Open the installed PWA while online, then close and reopen it.
4. If Android still shows the old/blank icon, remove only the home-screen
   shortcut and add/install it again from Chrome. The tracker data remains
   tied to the same site origin, but exporting a backup first is recommended.
