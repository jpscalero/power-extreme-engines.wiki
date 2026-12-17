# 🚀 Power Extreme Engines — Wiki

![Banner](https://raw.githubusercontent.com/jpscalero/power-extreme-engines/master/banner.png)

[![Release](https://img.shields.io/github/v/release/jpscalero/power-extreme-engines?sort=semver)](https://github.com/jpscalero/power-extreme-engines/releases)
[![CI](https://github.com/jpscalero/power-extreme-engines/actions/workflows/ci.yml/badge.svg)](https://github.com/jpscalero/power-extreme-engines/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/jpscalero/power-extreme-engines/blob/master/LICENSE)

High-performance engine suite for **Euro Truck Simulator 2** and **American Truck Simulator** (v1.58+).  
It adds **599 engines per truck**, from **100 HP to 30,000 HP** in 50 HP steps.

> 🇪🇸 Esta wiki está completa en español: empieza en **[Inicio](Inicio-ES)**. Todo el repositorio (README, guías, políticas y plantillas) también está en inglés y español.

---

## 📦 Packages

| Game | Package | Trucks | Engine files | Install folder |
| --- | --- | ---: | ---: | --- |
| Euro Truck Simulator 2 | `Power_Extreme_Engines_ETS2_v1.1.scs` | 26 | 15,574 | `Documents/Euro Truck Simulator 2/mod` |
| American Truck Simulator | `Power_Extreme_Engines_ATS_v1.1.scs` | 19 | 11,381 + 177 stock | `Documents/American Truck Simulator/mod` |

Total: **45 trucks** and **26,955 MegaPower engine files** across both games, plus **177 stock engine overrides** in the ATS package.

### 💰 Money x44.8 companion mod

| Game | Package | Effect |
| --- | --- | --- |
| Euro Truck Simulator 2 | `Power_Extreme_Money_x44.8_ETS2_v1.1.scs` | Job income x44.8 |
| American Truck Simulator | `Power_Extreme_Money_x44.8_ATS_v1.1.scs` | Job income x44.8 |

Multiplies fixed revenue and all income coefficients by 44.8 for Freight Market, Cargo Market, Quick Jobs and hired drivers. Expenses, fines, XP and starting money stay unchanged. See [Money x44.8](Money-x44.8).

Download the packages from [Releases](https://github.com/jpscalero/power-extreme-engines/releases) or build them from source.

---

## ⚡ Quick start

1. Download the `.scs` package for your game.
2. Copy it into the `mod` folder of that game in Documents.
3. Start the game, open **Mod Manager**, activate **Power Extreme Engines** and confirm.
4. Open a supported truck in a dealer or garage and choose any engine in the list (MegaPower or stock). All are available from level 1.
5. Optional: activate **Power Extreme Money x44.8** to multiply all job income by 44.8. See [Money x44.8](Money-x44.8).

Full steps and troubleshooting: **[Installation](Installation)**.

---

## 📚 Documentation map

| Page | What you find |
| --- | --- |
| [Installation](Installation) | English install guide, requirements, troubleshooting and uninstall |
| [Compatibility: ETS2](Compatibility-ETS2) | All 26 ETS2 trucks with internal names and engine folders |
| [Compatibility: ATS](Compatibility-ATS) | All 19 ATS trucks with internal names and engine folders |
| [Engine Catalog](Engine-Catalog) | Power range, torque table, torque curve, SII fields and naming rules |
| [Money x44.8](Money-x44.8) | Money multiplier mod: changed values, install, notes and troubleshooting |
| [Mod Structure](Mod-Structure) | Repository layout and archive layout inside the `.scs` |
| [Scripts and Build](Scripts-and-Build) | Generator, packer, validator, options and release steps |
| [Testing and CI](Testing-and-CI) | Unit tests, validation and GitHub Actions workflows |
| [FAQ](FAQ) | Common questions and answers |
| [Changelog](Changelog) | Version history summary |
| [Contributing](Contributing) | How to report bugs, suggest features and send pull requests |

---

## ✨ Highlights

- **Complete catalog:** 100 HP – 30,000 HP, step 50 HP, 599 engines per truck.
- **All engines from level 1:** every MegaPower engine uses `unlock: 0`. The ATS package also unlocks the 177 stock truck engines from level 1.
- **Stable torque curve:** low-RPM damping to reduce launch jumps and infinite wheelspin.
- **Correct internal names:** every unit is `eng_<hp>.<truck>.engine` in the real truck folder.
- **Original engine sounds:** each engine includes the truck's own `sound.sui`.
- **Separate ETS2 and ATS packages:** no mixed files, no conflicts between games.
- **Money x44.8 companion mod:** multiplies all job income by 44.8 with the native economy file and five changed values.
- **Automatic quality checks:** validator, 27 unit tests, CI on every push and pull request.

### Technical summary

| Parameter | Value |
| --- | --- |
| Power range | 100 HP – 30,000 HP |
| Power step | 50 HP |
| Torque | 4.8 Nm per HP (30,000 HP = 144,000 Nm) |
| Idle / RPM limit | 650 / 2500 RPM |
| Price | 2 |
| Icon | `engine_01` |
| Template source | `scripts/mod_spec.py` |

---

## 🔗 Project links

- [Source repository](https://github.com/jpscalero/power-extreme-engines)
- [Releases](https://github.com/jpscalero/power-extreme-engines/releases)
- [Issues](https://github.com/jpscalero/power-extreme-engines/issues/new/choose)
- [Repository docs](https://github.com/jpscalero/power-extreme-engines/tree/master/docs)

---

## 🇪🇸 Resumen

Suite de motores de alto rendimiento para **Euro Truck Simulator 2** y **American Truck Simulator** (v1.58+). Añade **599 motores por camión**, de **100 HP a 30.000 HP** en pasos de 50 HP. Hay un paquete `.scs` para cada juego: 26 camiones en ETS2 y 19 en ATS. Guía en español: **[Inicio](Inicio-ES)**.
