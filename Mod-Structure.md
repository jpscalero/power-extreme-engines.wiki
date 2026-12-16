# Mod Structure

This page explains how the repository and the `.scs` packages are organized.

---

## Repository layout

```text
power-extreme-engines/
├── .github/
│   ├── ISSUE_TEMPLATE/          # Bug report and feature request forms
│   ├── workflows/
│   │   ├── ci.yml               # Tests, generator check, validation
│   │   └── release.yml          # Build and publish on tags v*
│   ├── dependabot.yml
│   └── pull_request_template.md
├── docs/
│   ├── COMPATIBILITY.md
│   ├── DEVELOPMENT.md
│   ├── INSTALL.md
│   └── WIKI.md
├── mod_files/                   # ETS2 source files
│   └── def/vehicle/truck/<truck>/engine/eng_<hp>.sii
├── mod_files_ats/               # ATS source files
│   └── def/vehicle/truck/<truck>/engine/eng_<hp>.sii
├── scripts/
│   ├── mod_spec.py              # Shared specification (trucks, range, template)
│   ├── generator.py             # Writes the engine files
│   ├── packer.py                # Builds the .scs packages
│   └── validate.py              # Checks manifest, sources and packages
├── tests/
│   └── test_mod.py              # 17 unit tests
├── manifest.sii                 # Version and metadata
├── description.txt              # In-game description (EN/ES)
├── mod_icon.jpg                 # Mod icon (276x162 JPEG)
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

Generated `.scs` files are ignored by Git (`.gitignore`). They are built by `scripts/packer.py` and by the release workflow.

---

## Archive layout inside the `.scs`

A `.scs` mod is a ZIP archive. Both packages have this root:

```text
manifest.sii
description.txt
mod_icon.jpg
def/
└── vehicle/
    └── truck/
        └── <truck>/
            └── engine/
                ├── eng_100.sii
                ├── eng_150.sii
                ├── ...
                └── eng_30000.sii
```

Example paths:

- ETS2: `def/vehicle/truck/mercedes.actros2014/engine/eng_500.sii`
- ATS: `def/vehicle/truck/freightliner.cascadia2019/engine/eng_500.sii`

The ETS2 package contains only the 26 ETS2 truck folders. The ATS package contains only the 19 ATS truck folders.

---

## How the game loads an engine

1. The truck definition is `def/vehicle/truck/<truck>/data.sii`.
2. The game reads every engine accessory in `def/vehicle/truck/<truck>/engine/`.
3. Each file declares an `accessory_engine_data` unit named `<file_stem>.<truck>.engine`.
4. `@include "sound.sui"` loads the sound configuration from the same `engine/` folder in the game archives (the truck's original sounds). This line must start at column 0, with no tab or spaces before `@include`.
5. The engine appears in the engine selection list for that truck.

If the unit name or folder does not match the real truck internal name, the game ignores the engine or logs an error.

---

## Manifest and metadata

`manifest.sii`:

```text
SiiNunit
{
mod_package : .package_data {
	package_version: "1.1"
	display_name: "Power Extreme Engines (ETS2 & ATS, 100-30,000 HP)"
	author: "jpscalero"
	category[]: "tuning_parts"
	icon: "mod_icon.jpg"
	description_file: "description.txt"
}
}
```

- `package_version` is the only place to change the version. The packer names files from it (`Power_Extreme_Engines_ETS2_v<version>.scs`, `Power_Extreme_Engines_ATS_v<version>.scs`).
- `description.txt` contains the English and Spanish description shown in the game.
- `mod_icon.jpg` is shown in Mod Manager. It must be a JPEG of exactly 276x162 px (max 1 MB).
- `category[]` uses `tuning_parts`, one of the 18 valid SCS Mod Manager categories.

---

## Source folders

| Game | Source folder | Trucks | Engine files |
| --- | --- | ---: | ---: |
| ETS2 | `mod_files/` | 26 | 15,574 |
| ATS | `mod_files_ats/` | 19 | 11,381 |

Both trees are generated from `scripts/mod_spec.py`. Never edit the engine `.sii` files by hand: the validator compares every file with the template.

---

## Related pages

- [Engine Catalog](Engine-Catalog)
- [Scripts and Build](Scripts-and-Build)
- [Testing and CI](Testing-and-CI)
