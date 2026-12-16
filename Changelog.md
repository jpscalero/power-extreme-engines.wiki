# Changelog

Full history with all details: [CHANGELOG.md](https://github.com/jpscalero/ets2-antigravity-engines-extreme/blob/master/CHANGELOG.md).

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

### Release
- [v1.1 on GitHub](https://github.com/jpscalero/ets2-antigravity-engines-extreme/releases/tag/v1.1)

---

## v1.0 — 2026-04-30

### Added
- Initial release of Antigravity Extreme Engines.
- 599 engines from 100 HP to 30,000 HP.
- Custom torque curves for stability.
- Generator and packer scripts.
- Bilingual documentation (EN/ES).
- First GitHub Actions workflow.

---

## Unreleased (repository tooling)

### Added
- Shared specification module `scripts/mod_spec.py`.
- Validator `scripts/validate.py`.
- 15 unit tests in `tests/test_mod.py`.
- CI workflow (`ci.yml`) and updated release workflow.
- Issue forms, pull request template, Dependabot, `.gitattributes` and `.editorconfig`.
- Documentation: install guide, compatibility tables, development guide, full README.
- Improved wiki.

### Changed
- Packer reads the version from `manifest.sii` and accepts `--output-dir`.
- Line endings normalized with `.gitattributes`.

---

## Related pages

- [Home](Home)
- [Scripts and Build](Scripts-and-Build)
