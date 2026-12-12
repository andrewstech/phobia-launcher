# Phobia mod list

This folder is what the GitHub repo for the Phobia Launcher should look like. Upload it as a new
GitHub repo (or point the launcher's Settings at this folder to try it on your computer first).

```
phobia-modlist/
├── modlist.json              ← the launcher reads this (must be at the top)
├── README.md                 ← this note (optional)
└── mods/                     ← optional: mods kept inside this repo
    └── Example_Local_Mod/
        └── manifest.json     ← put the mod's .dll next to it
```

## modlist.json — one line per mod

| Where the mod comes from | How to write it |
|---|---|
| Thunderstore, newest version | `"Zehs-REPOLib"` or `{ "id": "Zehs-REPOLib" }` |
| Thunderstore, fixed version | `"Zehs-REPOLib-4.5.1"` or `{ "id": "Zehs-REPOLib", "version": "4.5.1" }` |
| A GitHub repo's newest release | `{ "id": "Phobia-REPO_Phobia", "github": "owner/repo" }` |
| A GitHub release with a set tag | add `"version": "v1.2.0"` |
| One download from a release with several | add `"asset": "part-of-the-file-name"` |
| A folder of a GitHub repo | add `"path": "folder/in/repo"` to the `github` line |
| A folder of this repo | `{ "id": "Me-MyMod", "path": "mods/MyMod" }` |
| A direct link to a .zip or .dll | `{ "id": "Me-MyMod", "url": "https://…/MyMod.zip" }` |
| Installed but switched off | add `"enabled": false` |

- Ids are `Author-ModName`: one dash between them, no dashes inside the names (use `_`).
- Thunderstore names come from the mod page address: `thunderstore.io/c/repo/p/Zehs/REPOLib/` → `Zehs-REPOLib`.
- A GitHub repo with no releases installs its current files.
- Mods a mod depends on (from its `manifest.json`) are installed from Thunderstore automatically.

**Before uploading:** replace `YOUR-GITHUB-NAME/REPO-Phobia` with the real repo of REPO Phobia, and
replace or delete the example mod in `mods/` (it's switched off).
