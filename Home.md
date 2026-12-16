# 🚀 Antigravity Extreme Engines — Wiki

![Banner](https://raw.githubusercontent.com/jpscalero/ets2-antigravity-engines-extreme/master/banner.png)

[![Release](https://img.shields.io/github/v/release/jpscalero/ets2-antigravity-engines-extreme?sort=semver)](https://github.com/jpscalero/ets2-antigravity-engines-extreme/releases)
[![CI](https://github.com/jpscalero/ets2-antigravity-engines-extreme/actions/workflows/ci.yml/badge.svg)](https://github.com/jpscalero/ets2-antigravity-engines-extreme/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/jpscalero/ets2-antigravity-engines-extreme/blob/master/LICENSE)

High-performance engine suite for **Euro Truck Simulator 2** and **American Truck Simulator** (v1.58+).  
It adds **599 engines per truck**, from **100 HP to 30,000 HP** in 50 HP steps.

> 🇪🇸 Esta wiki está completa en español: empieza en **[Inicio](Inicio-ES)**. Todo el repositorio (README, guías, políticas y plantillas) también está en inglés y español.

---

## 📦 Packages

| Game | Package | Trucks | Engine files | Install folder |
| --- | --- | ---: | ---: | --- |
| Euro Truck Simulator 2 | `Antigravity_Extreme_Engines_ETS2_v1.1.scs` | 26 | 15,574 | `Documents/Euro Truck Simulator 2/mod` |
| American Truck Simulator | `Antigravity_Extreme_Engines_ATS_v1.1.scs` | 19 | 11,381 | `Documents/American Truck Simulator/mod` |

Total: **45 trucks** and **26,955 engine files** across both games.

Download the packages from [Releases](https://github.com/jpscalero/ets2-antigravity-engines-extreme/releases) or build them from source.

---

## ⚡ Quick start

1. Download the `.scs` package for your game.
2. Copy it into the `mod` folder of that game in Documents.
3. Start the game, open **Mod Manager**, activate **Antigravity Extreme Engines** and confirm.
4. Open a supported truck in a dealer or garage and choose any **MegaPower** engine.

Full steps and troubleshooting: **[Installation](Installation)**.

---

## 📚 Documentation map

| Page | What you find |
| --- | --- |
| [Installation](Installation) | English install guide, requirements, troubleshooting and uninstall |
| [Compatibility: ETS2](Compatibility-ETS2) | All 26 ETS2 trucks with internal names and engine folders |
| [Compatibility: ATS](Compatibility-ATS) | All 19 ATS trucks with internal names and engine folders |
| [Engine Catalog](Engine-Catalog) | Power range, torque table, torque curve, SII fields and naming rules |
| [Mod Structure](Mod-Structure) | Repository layout and archive layout inside the `.scs` |
| [Scripts and Build](Scripts-and-Build) | Generator, packer, validator, options and release steps |
| [Testing and CI](Testing-and-CI) | Unit tests, validation and GitHub Actions workflows |
| [FAQ](FAQ) | Common questions and answers |
| [Changelog](Changelog) | Version history summary |
| [Contributing](Contributing) | How to report bugs, suggest features and send pull requests |

---

## ✨ Highlights

- **Complete catalog:** 100 HP – 30,000 HP, step 50 HP, 599 engines per truck.
- **Stable torque curve:** low-RPM damping to reduce launch jumps and infinite wheelspin.
- **Correct internal names:** every unit is `eng_<hp>.<truck>.engine` in the real truck folder.
- **Original engine sounds:** each engine includes the truck's own `sound.sui`.
- **Separate ETS2 and ATS packages:** no mixed files, no conflicts between games.
- **Automatic quality checks:** validator, 15 unit tests, CI on every push and pull request.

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

- [Source repository](https://github.com/jpscalero/ets2-antigravity-engines-extreme)
- [Releases](https://github.com/jpscalero/ets2-antigravity-engines-extreme/releases)
- [Issues](https://github.com/jpscalero/ets2-antigravity-engines-extreme/issues/new/choose)
- [Repository docs](https://github.com/jpscalero/ets2-antigravity-engines-extreme/tree/master/docs)

---

## 🇪🇸 Resumen

Suite de motores de alto rendimiento para **Euro Truck Simulator 2** y **American Truck Simulator** (v1.58+). Añade **599 motores por camión**, de **100 HP a 30.000 HP** en pasos de 50 HP. Hay un paquete `.scs` para cada juego: 26 camiones en ETS2 y 19 en ATS. Guía en español: **[Inicio](Inicio-ES)**.
