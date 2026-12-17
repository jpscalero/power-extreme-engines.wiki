# Testing and CI

The repository has a validator, a unit test suite and two GitHub Actions workflows.

---

## Unit tests

File: `tests/test_mod.py` — 27 tests using the standard library `unittest`.

```bash
python -m unittest discover -s tests -v
```

| Test class | Tests | What they check |
| --- | --- | --- |
| `TestSpec` | 5 | 599 HP values from 100 to 30,000; torque ratio; unique truck lists; rendered engine content; manifest version |
| `TestRepository` | 6 | Manifest fields; both source trees valid (45 trucks, 26,955 engines); 177 ATS stock engine overrides with `unlock: 0`; validator detects a locked stock override; every truck listed in README and `docs/COMPATIBILITY.md` (EN/ES); all bilingual doc pairs exist |
| `TestValidation` | 3 | Detects wrong accessory name, missing `sound.sui`, corrupt `.scs` archive |
| `TestPackaging` | 2 | Builds both packages in a temporary folder and validates them; checks package contents and that ETS2/ATS files are not mixed |
| `TestGenerator` | 1 | Generated ATS file equals the committed file |
| `TestMoney` | 8 | x44.8 values; stock templates; both Money sources valid; metadata valid; generator matches committed files; detects wrong value; both Money packages build and validate; exact package contents |

---

## Validator

```bash
python scripts/validate.py
python scripts/validate.py --packages
```

See [Scripts and Build](Scripts-and-Build) for every check. The validator is also used by both workflows.

---

## Workflows

### `CI` — `.github/workflows/ci.yml`

Triggers: push to `master` and every pull request.

| Step | Command |
| --- | --- |
| Unit tests | `python -m unittest discover -s tests -v` |
| Generated files up to date | `python scripts/generator.py` and `python scripts/money_generator.py`, then `git diff --exit-code` |
| Validate sources | `python scripts/validate.py` |
| Build and validate packages | `python scripts/packer.py` then `python scripts/validate.py --packages` |

### `Pack and Release Mod` — `.github/workflows/release.yml`

Trigger: push of a tag that starts with `v` (for example `v1.1`).

| Step | Command / action |
| --- | --- |
| Unit tests | `python -m unittest discover -s tests -v` |
| Validate sources | `python scripts/validate.py` |
| Build packages | `python scripts/packer.py` |
| Validate packages | `python scripts/validate.py --packages` |
| Publish release | `softprops/action-gh-release@v2` with `Power_Extreme_Engines_*.scs` |

The release includes both `.scs` files and automatic release notes.

### Dependabot

`.github/dependabot.yml` checks the GitHub Actions versions weekly.

---

## Line endings

- `.gitattributes` stores all text files with LF in Git.
- The generator writes `.sii` files with LF.
- This keeps Windows and Linux results identical in CI.

---

## Local pre-commit checklist

```bash
python -m unittest discover -s tests -v
python scripts/validate.py
python scripts/packer.py
python scripts/validate.py --packages
git status
```

---

## Related pages

- [Scripts and Build](Scripts-and-Build)
- [Contributing](Contributing)
- [Changelog](Changelog)
