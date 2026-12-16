# 💰 Power Extreme Money x44.8

**🇬🇧 English** · [🇪🇸 Español](Money-x44.8-ES)

Power Extreme Money x44.8 is a companion mod for **Euro Truck Simulator 2** and **American Truck Simulator** (v1.58+). It multiplies all job income by **44.8** and keeps the rest of the economy unchanged. The x44.8 multiplier is 60% more than the previous x28 version.

---

## 📦 Packages

| Game | Package | Install folder |
| --- | --- | --- |
| Euro Truck Simulator 2 | `Power_Extreme_Money_x44.8_ETS2_v1.1.scs` | `Documents/Euro Truck Simulator 2/mod` |
| American Truck Simulator | `Power_Extreme_Money_x44.8_ATS_v1.1.scs` | `Documents/American Truck Simulator/mod` |

Download from [Releases](https://github.com/jpscalero/power-extreme-engines/releases) or build them with the scripts.

---

## ✨ What changes

The mod replaces `def/economy_data.sii` with the game's native economy file. Only five income values are multiplied by 44.8:

| Field | What it pays | ETS2 stock | ETS2 x44.8 | ATS stock | ATS x44.8 |
| --- | --- | ---: | ---: | ---: | ---: |
| `fixed_revenue` | Fixed part of every job | 600 | 26,880 | 600 | 26,880 |
| `revenue_coef_per_km` | Freight Market and online/external jobs | 0.9 | 40.32 | 0.9 | 40.32 |
| `cargo_market_revenue_coef_per_km` | Cargo Market (own trailer) | 1.0 | 44.8 | 1.0 | 44.8 |
| `driver_revenue_coef_per_km` | Quick Jobs and hired drivers (freight/quick) | 0.67 | 30.016 | 0.67 | 30.016 |
| `driver_cargo_market_revenue_coef_per_km` | Hired drivers (Cargo Market) | 0.70 | 31.36 | 0.77 | 34.496 |

Every other line is identical to the stock game file for that game.

### Covered jobs

- Freight Market: payment per km x44.8 and fixed revenue x44.8.
- Cargo Market (own trailer): payment per km x44.8 and fixed revenue x44.8.
- Quick Jobs: payment per km x44.8 and fixed revenue x44.8.
- Hired drivers: x44.8 income coefficient in both freight-style and Cargo Market jobs.

### Not changed

- Fuel price, fuel consumption, AdBlue.
- Fines, tolls, ferries/trains, cargo damage penalties, abandoned job fine.
- Truck, trailer, garage and upgrade prices; loans and interest.
- XP, skill bonuses, level bonus, parking bonuses.
- Starting money, map, cargo, trucks, trailers, companies.
- Expenses are not multiplied. Only income is multiplied by 44.8.

---

## 📥 Installation

1. Close the game.
2. Copy the package for your game into the `mod` folder in Documents.
3. Start the game and open **Mod Manager**.
4. Move **Power Extreme Money x44.8** to the active list and confirm.
5. Load the profile and open the job market. Job prices show the x44.8 value.

Notes:

- Use only **one** economy mod at a time. If another economy mod is active, place **Power Extreme Money x44.8** above it. Do not combine two multipliers.
- No DLC required. Safe for existing profiles. Job offers refresh their price when the mod loads.
- Independent from Power Extreme Engines. Both mods can be active together.

---

## 🧪 Compatibility

- ETS2 v1.58+ and ATS v1.58+.
- Separate packages per game; do not mix them.
- After a major game patch, regenerate from the new `def/economy_data.sii` (see [Scripts and Build](Scripts-and-Build)).

---

## 🔧 Troubleshooting

| Problem | Check |
| --- | --- |
| Mod does not appear | File is in the correct `mod` folder and ends in `.scs` (not `.zip`). |
| Prices look normal | Mod is active, above other economy mods, and the profile was reloaded. |
| Economy conflict | Deactivate other mods that replace `def/economy_data.sii`. Only one can work. |
| Game errors | Search `economy_data` or `Power Extreme Money` in `game.log.txt`. |

Uninstall: deactivate the mod in **Mod Manager**, close the game and delete the `.scs` file. Prices return to stock values.

---

## Related pages

- [Home](Home)
- [Installation](Installation)
- [Mod Structure](Mod-Structure)
- [Scripts and Build](Scripts-and-Build)
- [Changelog](Changelog)
