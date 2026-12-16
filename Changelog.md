# Changelog

Full history with all details: [CHANGELOG.md](https://github.com/jpscalero/power-extreme-engines/blob/master/CHANGELOG.md).

---

## v1.1 — 2026-12-16

### Added
- American Truck Simulator support: 599 engines for 19 native ATS trucks (`mod_files_ats`).
- Separate ETS2 and ATS `.scs` packages.
- Original truck sounds through `@include "sound.sui"`.
- Missing ETS2 trucks: Renault T, Scania R, Streamline, R 2016, S 2016, S 2024e, Volvo FH16, FH16 2012, FH 2021, FH 2024.

### Fixed
- Mercedes-Benz New Actros folder and accessory names: `mercedes.actros_2014` → `mercedes.actros2014`.
- Generator now matches the shipped engine files and uses correct truck folder names.
- Packer builds both packages from absolute paths.
- Release workflow uses `actions/setup-python`.
- `@include "sound.sui"` starts at column 0 in every engine file, as the SII parser requires.
- Manifest category changed from the invalid `engine` value to `tuning_parts`.
- Mod icon is now a 276x162 JPG (`mod_icon.jpg`), the format required by the Mod Manager.
- Validator checks manifest categories, icon format and dimensions, and the `@include` column position.

### Release
- [v1.1 on GitHub](https://github.com/jpscalero/power-extreme-engines/releases/tag/v1.1)

---

## v1.0 — 2026-04-30

### Added
- Initial release of Power Extreme Engines.
- 599 engines from 100 HP to 30,000 HP.
- Custom torque curves for stability.
- Generator and packer scripts.
- Bilingual documentation (EN/ES).
- First GitHub Actions workflow.

---

## Unreleased (repository tooling)

### Added
- Power Extreme Money x44.8 companion mod for ETS2 and ATS: multiplies job income by 44.8 with the native economy file and five changed values.
- Money x44.8 generator, stock templates, metadata, packer/validator support and packages `Power_Extreme_Money_x44.8_ETS2_v1.1.scs` and `Power_Extreme_Money_x44.8_ATS_v1.1.scs`.
- Money x44.8 documentation: `docs/MONEY.md`, `docs/MONEY.es.md`, [Money x44.8](Money-x44.8) and [Money x44.8 (ES)](Money-x44.8-ES).
- Shared specification module `scripts/mod_spec.py`.
- Validator `scripts/validate.py`.
- 25 unit tests in `tests/test_mod.py`.
- CI workflow (`ci.yml`) and updated release workflow.
- Issue forms, pull request template, Dependabot, `.gitattributes` and `.editorconfig`.
- Documentation: install guide, compatibility tables, development guide, full README.
- Improved wiki.

### Changed
- Money mod multiplier raised by 40% from x20 to x28 and then by 60% to x44.8: same five income values, with x44.8 as the new default.
- Packer reads the version from `manifest.sii` and accepts `--output-dir`.
- Line endings normalized with `.gitattributes`.

---

## Related pages

- [Home](Home)
- [Scripts and Build](Scripts-and-Build)
