# Compatibility — American Truck Simulator

Package: `Power_Extreme_Engines_ATS_v1.1.scs`  
Supported trucks: **19**  
Engine files: **11,381** (19 × 599) + **177** stock engine overrides  
Target game version: **ATS v1.58+**

---

## Supported trucks

| Brand | Truck | Internal folder | Engine folder |
| --- | --- | --- | --- |
| Freightliner | Cascadia 2019 | `freightliner.cascadia2019` | `def/vehicle/truck/freightliner.cascadia2019/engine/` |
| Freightliner | Cascadia 2024 | `freightliner.cascadia2024` | `def/vehicle/truck/freightliner.cascadia2024/engine/` |
| International | 9900i | `intnational.9900i` | `def/vehicle/truck/intnational.9900i/engine/` |
| International | LoneStar | `intnational.lonestar` | `def/vehicle/truck/intnational.lonestar/engine/` |
| International | LT | `intnational.lt` | `def/vehicle/truck/intnational.lt/engine/` |
| Kenworth | T680 | `kenworth.t680` | `def/vehicle/truck/kenworth.t680/engine/` |
| Kenworth | T680 2022 | `kenworth.t680_2022` | `def/vehicle/truck/kenworth.t680_2022/engine/` |
| Kenworth | W900 | `kenworth.w900` | `def/vehicle/truck/kenworth.w900/engine/` |
| Mack | Anthem | `mack.anthem` | `def/vehicle/truck/mack.anthem/engine/` |
| Mack | Pinnacle | `mack.pinnacle` | `def/vehicle/truck/mack.pinnacle/engine/` |
| Peterbilt | 389 | `peterbilt.389` | `def/vehicle/truck/peterbilt.389/engine/` |
| Peterbilt | 579 | `peterbilt.579` | `def/vehicle/truck/peterbilt.579/engine/` |
| Volvo | VNL | `volvo.vnl` | `def/vehicle/truck/volvo.vnl/engine/` |
| Volvo | VNL 2018 | `volvo.vnl2018` | `def/vehicle/truck/volvo.vnl2018/engine/` |
| Volvo | VNL 2025 | `volvo.vnl2025` | `def/vehicle/truck/volvo.vnl2025/engine/` |
| Volvo | VNR Electric | `volvo.vnr_e` | `def/vehicle/truck/volvo.vnr_e/engine/` |
| Western Star | 49X | `westernstar.49x` | `def/vehicle/truck/westernstar.49x/engine/` |
| Western Star | 5700XE | `westernstar.5700xe` | `def/vehicle/truck/westernstar.5700xe/engine/` |
| Western Star | 57X | `westernstar.57x` | `def/vehicle/truck/westernstar.57x/engine/` |

---

## Truck count by brand

| Brand | Trucks |
| --- | ---: |
| Freightliner | 2 |
| International | 3 |
| Kenworth | 3 |
| Mack | 2 |
| Peterbilt | 2 |
| Volvo | 4 |
| Western Star | 3 |
| **Total** | **19** |

---

## What every truck gets

- 599 engine files: `eng_100.sii`, `eng_150.sii`, …, `eng_30000.sii`.
- One engine accessory per file: `eng_<hp>.<truck>.engine`, for example `eng_30000.kenworth.w900.engine`.
- The truck's original sound set through `@include "sound.sui"`.
- Price `2`, unlock level `0`.
- Stock engine overrides: all 177 stock engine files of the 19 ATS trucks, copied from ATS 1.62.2.2 with `unlock: 0` and no other changes, so the full engine list is available from level 1.

---

## Notes

- **International internal name:** SCS uses `intnational.*` (without the "er"), for example `intnational.lonestar`. This is correct and required by the game.
- **Volvo VNR Electric** (`volvo.vnr_e`) is included. It is an electric truck in the base game; the MegaPower engines are added as extra engine accessories.
- **Truck mods** are not supported. Only native SCS trucks are included.
- **Verification:** all 19 truck folders and their `sound.sui` files were checked against the game archives of ATS v1.58.
- **ATS v1.58 truck list:** Freightliner Cascadia 2019/2024, International 9900i/LoneStar/LT, Kenworth T680/T680 2022/W900, Mack Anthem/Pinnacle, Peterbilt 389/579, Volvo VNL/VNL 2018/VNL 2025/VNR Electric, Western Star 49X/5700XE/57X.

---

## Related pages

- [Compatibility: ETS2](Compatibility-ETS2)
- [Installation](Installation)
- [Engine Catalog](Engine-Catalog)
- [Mod Structure](Mod-Structure)
