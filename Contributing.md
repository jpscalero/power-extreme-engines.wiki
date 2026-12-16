# Contributing

Thank you for helping improve Antigravity Extreme Engines.

---

## Report a bug

Use the [Bug report form](https://github.com/jpscalero/ets2-antigravity-engines-extreme/issues/new/choose) and include:

- Game (ETS2 or ATS) and game version.
- Mod version.
- Truck and engine HP.
- What happened and how to reproduce it.
- Relevant lines from `Documents\<game>\game.log.txt`.

## Suggest a feature

Use the [Feature request form](https://github.com/jpscalero/ets2-antigravity-engines-extreme/issues/new/choose). Say if it is for ETS2, ATS, both games or the scripts.

## Send a pull request

1. Fork the repository and create a branch.
2. Edit `scripts/mod_spec.py` for trucks, power range or template. Do not edit generated `.sii` files by hand.
3. Run `python scripts/generator.py`.
4. Update docs and wiki pages if you add or remove a truck.
5. Run all checks:

   ```bash
   python -m unittest discover -s tests -v
   python scripts/validate.py
   python scripts/packer.py
   python scripts/validate.py --packages
   ```

6. Do not commit `.scs` files.
7. Open the pull request and complete the checklist.

## Code style

- Python: 4 spaces, standard library only.
- Keep `scripts/mod_spec.py` as the single source of truth.
- Keep compatibility with ETS2 v1.58+ and ATS v1.58+.
- Update `CHANGELOG.md` for visible changes.

## Security

Do not open a public issue for security problems in scripts or workflows. See [SECURITY.md](https://github.com/jpscalero/ets2-antigravity-engines-extreme/blob/master/SECURITY.md).

## Code of conduct

Be respectful and inclusive. See [CODE_OF_CONDUCT.md](https://github.com/jpscalero/ets2-antigravity-engines-extreme/blob/master/CODE_OF_CONDUCT.md).

---

## Related pages

- [Scripts and Build](Scripts-and-Build)
- [Testing and CI](Testing-and-CI)
- [FAQ](FAQ)
