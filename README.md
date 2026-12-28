# ClothTool

A free GTA V clothing pack tool for FiveM. Find problems in your packs, fix them and build a ready-to-use resource.

**No install, no account, no limits. Works offline and nothing is uploaded.**

![Uniforms, vests and jackets shown in ClothTool's 3D preview](media/clothtool-models.gif)

## Get started

Download `ClothTool.html` from [Releases](../../releases/latest) and open it, its made to be portable. <3 Credit EESFivePD. tool was done for inhouse projects and pack managment. 


Preview
 <img width="960" height="577" alt="clothtool-demo" src="https://github.com/user-attachments/assets/8f10e577-5747-466c-9827-07c56d8bd44a" />

1. **Add your files.** Drop a folder with `.ydd` models and `.ytd` textures. You can also drop a PNG or DDS onto a selected drawable. Vanilla-style names such as `jbib_000_u.ydd` are sorted automatically.
2. **Check the list.** The number on the left is the in-pack drawable number. Drag rows to reorder.
3. **Open Findings** and use **Fix all safe**.
4. **Build .zip**, unzip it into your server's `resources` folder and add `ensure yourname` to `server.cfg`.

<img width="1410" height="879" alt="ClothTool screenshot" src="https://github.com/user-attachments/assets/81659aa4-b5d9-4731-b4f8-0d0081ac874e" />

<img width="1376" height="878" alt="ClothTool screenshot" src="https://github.com/user-attachments/assets/9ff457c4-e696-406c-8eca-f0906db5eb2d" />

## See it in action

![ClothTool demo: 3D preview, findings, optimizer, export and models from OBJ](media/clothtool-demo.gif)

## Features

- **Checks and one-click fixes** for common pack problems
- **3D preview**, with your own body models if you want them
- **Texture tools:** resize, recompress and edit textures
- **Build LODs** to add medium and low detail levels to models that have none
- **Reduce polygons** on the high detail model
- **Models from OBJ** (Blender, Marvelous Designer) and bone weight painting
- **Live link** with Blender and Photoshop
- **Tattoos**, placed by clicking on a body model
- **Hide hair** under masks
- **Number list** showing each item's old and new number after merging packs
- **Exports:** FiveM resource, singleplayer `dlc.rpf` and addon ped (with your own `.yft`)

### Build LODs

<img width="1140" height="312" alt="Build LODs" src="https://github.com/user-attachments/assets/2cc2fb69-c394-4bc4-b085-31287281c2bf" />

Use it on one drawable, from Findings, or for every drawable at once on the Optimize tab. The high detail model is left as it was. Items with cloth physics, existing LODs or mostly seams are skipped.

## Good to know

- **GTA V Legacy files only.** Enhanced (gen9) and escrow-encrypted files cannot be read or written.
- **Test before you go live.** Try new builds on a test server and keep a backup of your original pack.
- **The game body is not included.** Use **Load body** with body parts you exported from your own game. **Keep on ped** keeps a piece visible while you work on others.
- **Cloth physics** can be added from a `.yld` file or removed, but not edited.
- **Live link:** for Blender, export the OBJ over the same file (the add-on in `blender/` does this on every save). For Photoshop, save a PSD (8-bit RGB, maximise compatibility). Then use **Live link file** on the drawable.
- **Large packs** are split automatically at 128 drawables per type.
- **Autosave** keeps your last session in the browser. Use **Save** for a real backup.

**Shortcuts:** `Ctrl+Z` undo, `Ctrl+S` save, `Delete` removes, `Ctrl`/`Shift` + click selects several.














## For developers

```
node build.mjs     # builds dist/ClothTool.html, no packages needed
npm ci             # once, for the checks
npm run check      # formatting, lint and tests
```

See [BUILDING.md](BUILDING.md) for the Windows app and releases, and [CHANGELOG.md](CHANGELOG.md) for what changed.

## Credits

File formats follow the open-source [CodeWalker](https://github.com/dexyfex/CodeWalker) project by dexyfex.
This tool is not affiliated with Durty, Rockstar Games or Cfx.re.
