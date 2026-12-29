# Changelog

## 1.4.11
- **Pack size:** choose 128 (default) or 255 drawables per clothing type in one pack, under **Export** (and in Settings for new projects). 255 needs FiveM with the newer component sync on server and players. Props stay at 128.
- Fixed: a pack with several full prop types could hold more than 255 props and break its .ymt.
- Light theme: the 3D views are now a darker grey studio with a clearer floor grid.
- Fixed: compressing a non-square texture stretched it (4096x2048 became 2048x2048; now 2048x1024). Textures already compressed this way keep the stretched shape: undo, or add the original again.
- Fixed: with many items in the list, double-click could rename the item above the one you clicked.
- Fixed: adding female hair could replace male hair, and the other way round. If your Hair list is mixed, use **Settings > Remove ped** and add the ped and hair again.

## 1.4.10
- **Hair on the ped:** hairstyles are saved once with the ped. Pick one from the **Hair** list; **Add hair** adds more from any folder.
- Fixed: hair was covered by flat panels in the preview.
- Masks with **Hides hair** show the flatter base game hairstyle in the preview.
- If you set the ped up in 1.4.9, drop the ped folder in again to get the hair.

## 1.4.9
- **Model only / On ped** switch: see clothing on its own or on a male or female ped, built from your own exported game files.
- Set the ped up **once**: drop the folder into the window (or pick it in Settings). It is remembered and also used by the texture editor, weight painting and tattoo placement.
- **Resize**: overall size, width, depth, height and position, with a live preview. Applies to every detail level and the first-person model; Ctrl+Z undoes it. Not for pieces with cloth physics.
- Fixed: the 3D preview did not refresh after Undo changed a model.
- Hats, glasses and earrings sit on the ped's head.
- Fixed: the **Front** and **Back** buttons were swapped.
- New dark online guide (`docs/index.html`), including how to get the ped files from your own game.
- The GIFs moved from `media/` to `docs/media/` so the guide can use them.
- Help page, README and roadmap updated to match.

## 1.4.8
- Settings: larger text, autosave on or off, ask before deleting.

## 1.4.7
- Settings for new projects: default resource name, resource version and largest texture size.

## 1.4.6
- The window remembers its size and position (can be turned off in Settings).
- "Check for updates" button in Settings.

## 1.4.5
- Settings tab: language (Danish and English), dark or light theme, bug report and feature request links.
- Check that a download is genuine by comparing its SHA-256 with the files published on GitHub.
- Status log of errors and warnings, saved on your computer.
- Developer tab with a detailed log, unlocked by clicking the version number seven times.

## 1.4.4
- Find source files: pick your pack folder and items with an unknown folder are linked to their files by content. Nothing is added or renamed.
- The Windows app remembers file locations on your computer, so Show in folder works again after reopening a project. Project files still hold no full paths.

## 1.4.3
- Show in folder and Copy path for the selected model and texture are now at the top of the side panel.

## 1.4.2
- Search looks through all genders and types, and finds items by texture or model file name, pack name or folder.
- The side panel shows where the model and selected texture were imported from, with Show in folder in the Windows app, and the file name the item gets after Build.
- Rename an item in the list with a double-click or F2. This is the name shown in the tool; game file names do not change.
- The list shows which pack each item came from.

## 1.4.1
- Fixed: Reduce polygons on several drawables no longer stops when one model fails; the others are still reduced.
- Code clean-up: the screen code is split into one file per feature, and vertex editing moved into the mesh module.

## 1.4.0
- Build LODs: adds medium and low detail levels to models that have none. The high detail model is left as it was.
- Code formatted with Prettier and checked with ESLint; automated tests added. A release now stops if a check fails.

## 1.3.0
- Reduce polygons on a drawable's high LOD.
- Load your own body models into the 3D preview.
- Number list (.csv) showing where imported items moved, for merging packs.
- Fixed: pack names beginning with "p" lost that letter on import, so their flags and heel settings were not restored.

## 1.2.1
- Fixed: models and textures that OpenIV and CodeWalker open, but were reported as corrupt or encrypted.

## 1.2.0
- Windows app (installer and portable). The installed app updates itself from GitHub Releases; the portable one shows a notice.
- Build, web and release scripts in `tools/`.

## 1.1.0
- OBJ import, weight painting, live link, tattoo placement, singleplayer build, addon peds, hair hiding.

## 1.0.0
- First version.
