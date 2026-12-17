# Compatibilidad — American Truck Simulator (ES)

Paquete: `Power_Extreme_Engines_ATS_v1.1.scs`  
Camiones compatibles: **19**  
Archivos de motor: **11.381** (19 × 599) + **177** motores de serie sustituidos  
Versión objetivo: **ATS v1.58+**

---

## Camiones compatibles

| Marca | Camión | Carpeta interna | Carpeta de motores |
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

## Notas

- **Cada camión recibe** 599 archivos `eng_<hp>.sii` con la unidad `eng_<hp>.<truck>.engine`, precio 2 y sonido original del camión (`@include "sound.sui"`).
- **Motores de serie:** el paquete incluye los 177 archivos de motor de serie de los 19 camiones de ATS, copiados de ATS 1.62.2.2 con `unlock: 0` y sin otros cambios. Toda la lista de motores está disponible desde el nivel 1.
- **International** usa `intnational.*` (sin "er"), por ejemplo `intnational.lonestar`. Es el nombre interno oficial de SCS y debe coincidir con el juego.
- **Volvo VNR Electric** (`volvo.vnr_e`) está incluido. Es un camión eléctrico del juego base; los motores MegaPower se añaden como accesorios de motor extra.
- **Camiones moddeados:** no son compatibles.
- **Verificación:** las 19 carpetas de camión y sus archivos `sound.sui` se comprobaron con los archivos del juego ATS v1.58.

---

## Páginas relacionadas

- [Compatibilidad ETS2](Compatibilidad-ETS2-ES)
- [Instalación](Instalacion-ES)
- [Catálogo de motores](Catalogo-de-Motores-ES)
