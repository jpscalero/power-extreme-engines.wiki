# Compatibility — Euro Truck Simulator 2

Package: `Antigravity_Extreme_Engines_ETS2_v1.1.scs`  
Supported trucks: **26**  
Engine files: **15,574** (26 × 599)  
Target game version: **ETS2 v1.58+**

---

## Supported trucks

| Brand | Truck | Internal folder | Engine folder |
| --- | --- | --- | --- |
| DAF | DAF 2021 | `daf.2021` | `def/vehicle/truck/daf.2021/engine/` |
| DAF | DAF XD | `daf.xd` | `def/vehicle/truck/daf.xd/engine/` |
| DAF | DAF XF 105 | `daf.xf` | `def/vehicle/truck/daf.xf/engine/` |
| DAF | DAF XF Electric | `daf.xf_electric` | `def/vehicle/truck/daf.xf_electric/engine/` |
| DAF | DAF XF Euro 6 | `daf.xf_euro6` | `def/vehicle/truck/daf.xf_euro6/engine/` |
| Iveco | Stralis Hi-Way | `iveco.hiway` | `def/vehicle/truck/iveco.hiway/engine/` |
| Iveco | Stralis | `iveco.stralis` | `def/vehicle/truck/iveco.stralis/engine/` |
| Iveco | S-Way | `iveco.sway` | `def/vehicle/truck/iveco.sway/engine/` |
| MAN | TGX | `man.tgx` | `def/vehicle/truck/man.tgx/engine/` |
| MAN | TGX 2020 | `man.tgx_2020` | `def/vehicle/truck/man.tgx_2020/engine/` |
| MAN | TGX Euro 6 | `man.tgx_euro6` | `def/vehicle/truck/man.tgx_euro6/engine/` |
| Mercedes-Benz | Actros | `mercedes.actros` | `def/vehicle/truck/mercedes.actros/engine/` |
| Mercedes-Benz | New Actros | `mercedes.actros2014` | `def/vehicle/truck/mercedes.actros2014/engine/` |
| Renault | E-Tech T | `renault.etech_t` | `def/vehicle/truck/renault.etech_t/engine/` |
| Renault | Magnum | `renault.magnum` | `def/vehicle/truck/renault.magnum/engine/` |
| Renault | Premium | `renault.premium` | `def/vehicle/truck/renault.premium/engine/` |
| Renault | T | `renault.t` | `def/vehicle/truck/renault.t/engine/` |
| Scania | R | `scania.r` | `def/vehicle/truck/scania.r/engine/` |
| Scania | R 2016 | `scania.r_2016` | `def/vehicle/truck/scania.r_2016/engine/` |
| Scania | S 2016 | `scania.s_2016` | `def/vehicle/truck/scania.s_2016/engine/` |
| Scania | S 2024e | `scania.s_2024e` | `def/vehicle/truck/scania.s_2024e/engine/` |
| Scania | Streamline | `scania.streamline` | `def/vehicle/truck/scania.streamline/engine/` |
| Volvo | FH16 (2009) | `volvo.fh16` | `def/vehicle/truck/volvo.fh16/engine/` |
| Volvo | FH16 2012 | `volvo.fh16_2012` | `def/vehicle/truck/volvo.fh16_2012/engine/` |
| Volvo | FH 2021 | `volvo.fh_2021` | `def/vehicle/truck/volvo.fh_2021/engine/` |
| Volvo | FH 2024 | `volvo.fh_2024` | `def/vehicle/truck/volvo.fh_2024/engine/` |

---

## Truck count by brand

| Brand | Trucks |
| --- | ---: |
| DAF | 5 |
| Iveco | 3 |
| MAN | 3 |
| Mercedes-Benz | 2 |
| Renault | 4 |
| Scania | 5 |
| Volvo | 4 |
| **Total** | **26** |

---

## What every truck gets

- 599 engine files: `eng_100.sii`, `eng_150.sii`, …, `eng_30000.sii`.
- One engine accessory per file: `eng_<hp>.<truck>.engine`, for example `eng_30000.mercedes.actros2014.engine`.
- The truck's original sound set through `@include "sound.sui"`.
- Price `2`, unlock level `0`.

---

## Notes

- **Internal names are case-sensitive on Linux tools** and must match the game files exactly. The validator checks every folder.
- **Mercedes-Benz New Actros** uses `mercedes.actros2014` (without underscore). Older versions of this mod had a wrong folder name; it is fixed since v1.1.
- **Electric trucks** `daf.xf_electric` and `renault.etech_t` are included for completeness. They are Quick Job trucks in the base game.
- **Modded trucks** are not supported. They use other internal folder names.
- Trucks added by future SCS updates are added when their internal name is confirmed in the game files.

---

## Related pages

- [Compatibility: ATS](Compatibility-ATS)
- [Installation](Installation)
- [Engine Catalog](Engine-Catalog)
- [Mod Structure](Mod-Structure)
