# ClothTool

A free GTA V clothing pack tool for FiveM. Find problems in your packs, fix them and build a ready-to-use resource.

**Windows app, with an installer or as a portable exe. No account, no limits. Works offline and your files are never uploaded.**

![Uniforms, vests and jackets shown in ClothTool's 3D preview](docs/media/clothtool-models.gif)

**[Read the guide](https://trko0045.github.io/ClothTool/)** · **[Download](../../releases/latest)**

## Get started

Credit EESFivePD for the tool - Enjoy - Tool was made to manage asset packs and optimize packs for EESFivePD

Pick one from [Releases](../../releases/latest):

| Download | Best for | Updates |
|---|---|---|
| `ClothTool-Setup-<version>.exe` (installer) | Everyday use | Downloads the new version itself, then you pick **Restart now** or **Later** |
| `ClothTool-<version>-portable.exe` | Running without installing | Tells you and can open the download page |

With **Later**, the installed app updates when you close it.

> The app is not code signed, so Windows may say it protected your PC. If you downloaded it from the Releases page here, choose **More info**, then **Run anyway**.

1. **Add your files.** Drop a folder with `.ydd` models and `.ytd` textures. You can also drop a PNG or DDS onto a selected drawable. Vanilla-style names such as `jbib_000_u.ydd` are sorted automatically.
2. **Check the list.** The number on the left is the in-pack drawable number. Drag rows to reorder.
3. **Open Findings** and use **Fix all safe**.
4. **Build .zip**, unzip it into your server's `resources` folder and add `ensure yourname` to `server.cfg`.

<img width="1410" height="879" alt="ClothTool screenshot" src="https://github.com/user-attachments/assets/81659aa4-b5d9-4731-b4f8-0d0081ac874e" />

<img width="1376" height="878" alt="ClothTool screenshot" src="https://github.com/user-attachments/assets/9ff457c4-e696-406c-8eca-f0906db5eb2d" />

## See it in action

![ClothTool demo: 3D preview, findings, optimizer, export and models from OBJ](docs/media/clothtool-demo.gif)

## Preview on your own ped

The game body is not included, so you take it from your own copy of GTA V. You only do this once:

1. Export the `mp_m_freemode_01` and `mp_f_freemode_01` files with OpenIV or CodeWalker ([step by step](https://trko0045.github.io/ClothTool/#ped)).
2. Drag the folder holding them into ClothTool and choose **Use as ped**.

The same ped is then used in the preview, the texture editor, weight painting and tattoo placement.

The hairstyles in that folder are saved too. Pick one from the **Hair** list to test hats and masks, or use **Add hair** for more.

## Features

- **Checks and one-click fixes** for common pack problems
- **3D preview** of the piece alone or on a male or female ped, built from your own game files
- **Resize** a model: size, width, depth, height and position, with a live preview
- **Texture tools:** resize, recompress and edit textures
- **Build LODs** to add medium and low detail levels to models that have none
- **Reduce polygons** on the high detail model
- **Models from OBJ** (Blender, Marvelous Designer) and bone weight painting
- **Live link** with Blender and Photoshop
- **Tattoos**, placed by clicking on the ped
- **Hide hair** under masks
- **Number list** showing each item's old and new number after merging packs
- **Exports:** FiveM resource, singleplayer `dlc.rpf` and addon ped (with your own `.yft`)

### Build LODs

<img width="1140" height="312" alt="Build LODs" src="https://github.com/user-attachments/assets/2cc2fb69-c394-4bc4-b085-31287281c2bf" />

Use it on one drawable, from Findings, or for every drawable at once on the Optimize tab. The high detail model is left as it was. Items with cloth physics, existing LODs or mostly seams are skipped.

## Settings, logs and safety
- **⚙ Settings:** Danish or English, dark or light theme, text size, window memory, autosave, ask before deleting, defaults for new projects, update check, bug report and feature request buttons.
- **Is this copy genuine?** Compares a ClothTool `.exe` with the fingerprint GitHub has for the published release. A tampered app could fake its own answer, so only download from [Releases](https://github.com/Trko0045/ClothTool/releases).
- **Logs** stay on your PC. Errors and warnings are saved in `%APPDATA%\ClothTool\logs` (installed) or in `ClothTool-logs` next to the portable `.exe`.
- **Developer tab:** click the version number seven times for a detailed log. Turn it off from the same tab.

## Good to know

- **GTA V Legacy files only.** Enhanced (gen9) and escrow-encrypted files cannot be read or written.
- **Test before you go live.** Try new builds on a test server and keep a backup of your original pack.
- **Load body** adds other body parts, and **Keep on ped** keeps a piece visible while you work on others.
- **Resize** changes the model itself. Check the fit in game: large changes can clip when the ped moves.
- **Cloth physics** can be added from a `.yld` file or removed, but not edited.
- **Live link:** for Blender, export the OBJ over the same file (the ClothTool Blender add-on, `clothtool_live.py`, does this on every save). For Photoshop, save a PSD (8-bit RGB, maximise compatibility). Then use **Live link file** on the drawable.
- **Large packs** are split automatically at 128 drawables per type, or 255 for clothing on newer FiveM (**Export > Pack size**; props stay at 128).
- **Autosave** keeps your last session on this PC. Use **Save** for a real backup.

**Shortcuts:** `Ctrl+Z` undo, `Ctrl+S` save, `Delete` removes, `Ctrl`/`Shift` + click selects several.

## Bugs and ideas

- [Report a bug](../../issues/new?template=bug_report.yml)
- [Request a feature](../../issues/new?template=feature_request.yml)

Issues are public. Do not post server details or files you are not allowed to share.

## Licence

Free to use, not open source. © 2026 cmdrGreen. All rights reserved. See [LICENSE](LICENSE).

## Credits

File formats follow the open-source [CodeWalker](https://github.com/dexyfex/CodeWalker) project by dexyfex.
This tool is not affiliated with Durty, Rockstar Games or Cfx.re.
