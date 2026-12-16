# Scripts and Build

All tools are in `scripts/` and use only the Python standard library. Python 3.9 or newer is enough.

---

## Requirements

- Python 3.9+
- Git (only to clone and commit)

```bash
git clone https://github.com/jpscalero/power-extreme-engines.git
cd power-extreme-engines
```

No `pip install` is needed.

---

## Commands

```bash
# Rebuild all engine .sii files and both Money x44.8 economy files
python scripts/generator.py
python scripts/money_generator.py

# Run the unit tests
python -m unittest discover -s tests -v

# Validate sources (engines + Money x44.8)
python scripts/validate.py

# Build all four .scs packages (engines + Money x44.8)
python scripts/packer.py

# Validate sources and built packages
python scripts/validate.py --packages
```

---

## `mod_spec.py` — single source of truth

`scripts/mod_spec.py` holds everything shared by the other scripts:

| Constant / function | Purpose |
| --- | --- |
| `ETS2_TRUCKS` | Dict of internal name → display name (26 trucks) |
| `ATS_TRUCKS` | Dict of internal name → display name (19 trucks) |
| `GAMES` | Game metadata: label, short name, trucks, source folder |
| `HP_START`, `HP_END`, `HP_STEP` | `100`, `30000`, `50` |
| `TORQUE_PER_HP` | `4.8` |
| `PRICE`, `ICON`, `RPM_IDLE`, `RPM_LIMIT` | Engine constants |
| `ENGINE_TEMPLATE` | Engine `.sii` template |
| `horsepowers()` | Returns the 599 HP values |
| `torque_for(hp)` | Returns `int(hp * 4.8)` |
| `render_engine(truck, hp)` | Returns the complete `.sii` text |
| `engine_rel_path(truck, hp)` | Returns `def/vehicle/truck/<truck>/engine/eng_<hp>.sii` |
| `mod_filename(game, version)` | Returns the package file name |
| `read_version(base_dir)` | Reads `package_version` from `manifest.sii` |
| `MONEY_MULTIPLIER`, `MONEY_STOCK`, `MONEY_GAMES` | Money x44.8 multiplier (44.8), stock values and game paths |
| `scaled_value()`, `expected_money_values()`, `money_mod_filename()` | Money x44.8 calculations and package names |

---

## `generator.py`

Writes every engine file for ETS2 and/or ATS using `mod_spec.render_engine()`.

| Option | Values | Default | Description |
| --- | --- | --- | --- |
| `--game` | `ets2`, `ats`, `all` | `all` | Game(s) to generate |
| `--root` | path | repository root | Repository root folder |

Examples:

```bash
python scripts/generator.py --game ets2
python scripts/generator.py --game ats
python scripts/generator.py --root C:/path/to/repo
```

Output example:

```text
INFO: [ETS2] Generated 15574 engine files across 26 trucks.
INFO: [ATS] Generated 11381 engine files across 19 trucks.
```

---

## `money_generator.py`

Writes `money_files/def/economy_data.sii` (ETS2) and `money_files_ats/def/economy_data.sii` (ATS) from the stock templates in `money_templates/`. It multiplies the five income values by `MONEY_MULTIPLIER` (44.8) and keeps every other line unchanged.

| Option | Values | Default | Description |
| --- | --- | --- | --- |
| `--game` | `ets2`, `ats`, `all` | `all` | Game(s) to generate |
| `--root` | path | repository root | Repository root folder |

```text
INFO: [ETS2] Generated def/economy_data.sii (x44.8).
INFO: [ATS] Generated def/economy_data.sii (x44.8).
```

---

## `packer.py`

Builds the four `.scs` ZIP archives (engine mod + Money x44.8 mod) from the source folders and their metadata files.

| Option | Values | Default | Description |
| --- | --- | --- | --- |
| `--output-dir` | path | repository root | Folder for the generated `.scs` files |
| `--mod` | `engines`, `money`, `all` | `all` | Package family to build |

Output names come from `manifest.sii`:

- `Power_Extreme_Engines_ETS2_v<version>.scs`
- `Power_Extreme_Engines_ATS_v<version>.scs`
- `Power_Extreme_Money_x44.8_ETS2_v<version>.scs`
- `Power_Extreme_Money_x44.8_ATS_v<version>.scs`

Example:

```bash
python scripts/packer.py --output-dir dist
```

---

## `validate.py`

Checks the repository and, optionally, the packages.

| Option | Values | Default | Description |
| --- | --- | --- | --- |
| `--game` | `ets2`, `ats`, `all` | `all` | Game(s) to validate |
| `--root` | path | repository root | Repository root folder |
| `--packages` | flag | off | Also validate the `.scs` files in the root |

What it checks:

- `manifest.sii`: required fields, valid categories, referenced icon and description files, icon is a 276x162 JPEG (max 1 MB), balanced braces.
- Money x44.8: `money_mod/manifest.sii` and metadata, stock templates, generated `def/economy_data.sii` with all five income values exactly x44.8.
- Truck folders: all expected folders exist and no unexpected folder is present.
- Engine files: exactly 599 per truck, file names `eng_100.sii` … `eng_30000.sii`, no extra files.
- Engine content: matches the generator template, accessory name equals `eng_<hp>.<truck>.engine`, torque equals `int(hp × 4.8)`, `@include "sound.sui"` is present at column 0.
- Packages (`--packages`): valid ZIP, required root files, manifest version, all expected engine paths, no extra engine paths, engine content valid. Also validates both Money x44.8 packages (exact files, manifest, icon and economy data).

Successful output:

```text
[ETS2] version=1.1 trucks=26 engines=15574
[ATS] version=1.1 trucks=19 engines=11381
[MONEY ETS2] version=1.1 multiplier=x44.8 files=1
[MONEY ATS] version=1.1 multiplier=x44.8 files=1
OK: all checks passed.
```

With `--packages`, each line also shows `package_engines=...`.

The exit code is `0` on success and `1` on failure.

---

## Common tasks

### Change the engine template

1. Edit `ENGINE_TEMPLATE` (or constants) in `scripts/mod_spec.py`.
2. Run `python scripts/generator.py`.
3. Run the tests and `python scripts/validate.py`.
4. Commit the script change and the regenerated files.

### Add a supported truck

1. Add `"<internal.name>": "<Display Name>"` to `ETS2_TRUCKS` or `ATS_TRUCKS` in `scripts/mod_spec.py`.
   The internal name is the folder name under `def/vehicle/truck/` in the game archives.
2. Run `python scripts/generator.py`.
3. Update `README.md`, `docs/COMPATIBILITY.md`, [Compatibility: ETS2](Compatibility-ETS2) or [Compatibility: ATS](Compatibility-ATS).
4. Run tests and validator. `test_docs_list_all_trucks` checks that the truck appears in README and docs.

### Remove a supported truck

1. Delete the truck from `scripts/mod_spec.py`.
2. Delete the old folder `mod_files*/def/vehicle/truck/<truck>/`.
3. Update the docs and run tests and validator.

### Release a new version

1. Update `package_version` in `manifest.sii`.
2. Update `CHANGELOG.md` and the version strings in `README.md`, `docs/INSTALL.md` and the wiki.
3. Commit and push to `master`.
4. Create and push a tag:

   ```bash
   git tag -a v1.2 -m "Power Extreme Engines v1.2"
   git push origin v1.2
   ```

5. The `Pack and Release Mod` workflow runs tests and validation, builds both packages and publishes the GitHub release.

---

## Related pages

- [Mod Structure](Mod-Structure)
- [Testing and CI](Testing-and-CI)
- [Engine Catalog](Engine-Catalog)
