# Frequently Asked Questions

## General

### Which games does the mod support?

Euro Truck Simulator 2 and American Truck Simulator, version 1.58 or newer. Each game has its own `.scs` package.

### Why are there two `.scs` files?

ETS2 and ATS use different truck folders and internal names. The ETS2 package has the 26 ETS2 trucks and the ATS package has the 19 ATS trucks. Use only the package for the game you play.

### How many engines are there?

599 engines per truck, from 100 HP to 30,000 HP in steps of 50 HP. That is 15,574 engine files for ETS2 and 11,381 for ATS (26,955 in total).

### Does the mod change truck models, sounds or gearboxes?

No. It only adds engine definitions. Every engine uses the truck's original sound set with `@include "sound.sui"`.

### Can I use it with other mods?

Yes, normally. If another mod changes the engines of the same truck, put one mod above the other in Mod Manager, or disable one of them.

### Does it work with truck mods (third-party trucks)?

No. Only the native SCS trucks listed in [Compatibility: ETS2](Compatibility-ETS2) and [Compatibility: ATS](Compatibility-ATS) are supported.

### Is it safe for my profile / save?

The mod only adds engine accessories. If you remove it while a truck uses a MegaPower engine, buy a stock engine for that truck before you remove the mod.

### Does it work in multiplayer / TruckersMP?

The mod is not designed or tested for TruckersMP or Convoy. TruckersMP requires its own mod approval. Convoy needs all players to use the same mod version.

---

## Installation

### The mod does not appear in Mod Manager

- Check that the file is in the correct folder:
  - `Documents\Euro Truck Simulator 2\mod`
  - `Documents\American Truck Simulator\mod`
- The file must end in `.scs`. Do not rename it to `.zip`.
- Do not unpack the `.scs` file.

### The mod is active but a truck has no MegaPower engines

- Check that the truck is in the compatibility list.
- Make sure you use the package for the correct game.
- If the game updated recently, the truck internal name may have changed. Open an issue with the truck name and your `game.log.txt`.

### Why do I only see engines up to a certain HP?

The full list has 599 entries. Use the scroll bar in the engine list. The highest engine is `MegaPower 30000 HP`.

### Are electric trucks supported?

Yes, the native electric trucks are included: `daf.xf_electric`, `renault.etech_t` (ETS2) and `volvo.vnr_e` (ATS). In the base game they are Quick Job trucks.

---

## Engines and physics

### Why is the torque so high?

Torque is **4.8 Nm per HP**. For example, 30,000 HP gives 144,000 Nm. This editor ratio is intentional for the extreme power range.

### Why does the truck spin its wheels at low speed?

High torque with low grip spins the wheels. The shared torque curve limits power at low RPM to reduce this: 0% at 300 RPM, 10% at 440 RPM, 100% at 1000–1500 RPM, 70% at 2100 RPM, 0% at 2500 RPM. Start with a smaller engine (750–1500 HP) for easier driving.

### All engines cost 2. Is that intended?

Yes. The price is the same for all engines so you can test any power level.

### Can I change the price, torque curve or RPM values?

Yes. Edit `scripts/mod_spec.py`, run `python scripts/generator.py`, then run tests and `python scripts/validate.py`. See [Scripts and Build](Scripts-and-Build).

### Why is `mercedes.actros2014` written without an underscore?

Because that is the real internal folder name in ETS2. Older versions of this mod used `mercedes.actros_2014`, and the game did not show those engines. It is fixed since v1.1.

### Why is `intnational.*` written without "er"?

That is the real internal name SCS uses for International trucks in ATS (for example `intnational.lonestar`). It must match the game files.

---

## Development

### Do I need Python packages to build the mod?

No. Python 3.9 or newer is enough. All scripts use only the standard library.

### Which commands should I run before a pull request?

```bash
python -m unittest discover -s tests -v
python scripts/validate.py
python scripts/packer.py
python scripts/validate.py --packages
```

### How do I release a new version?

Update `package_version` in `manifest.sii`, commit, then push a tag `vX.Y`. The release workflow builds and publishes both `.scs` files. See [Scripts and Build](Scripts-and-Build).

### Where do I report a bug?

Use the [issue forms](https://github.com/jpscalero/ets2-antigravity-engines-extreme/issues/new/choose) and include game, version, truck, engine HP and relevant `game.log.txt` lines.

---

## Related pages

- [Installation](Installation)
- [Engine Catalog](Engine-Catalog)
- [Compatibility: ETS2](Compatibility-ETS2)
- [Compatibility: ATS](Compatibility-ATS)
- [Preguntas frecuentes (ES)](Preguntas-Frecuentes-ES)
