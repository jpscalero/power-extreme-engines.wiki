# Engine Catalog

Every supported truck gets the same catalog of **599 engines**: from **100 HP** to **30,000 HP** in steps of **50 HP**.

---

## Power and torque

Torque formula: **`torque = int(hp × 4.8)`** (Nm).

| Engine | Torque (Nm) | Torque (lb-ft, approx.) |
| ---: | ---: | ---: |
| `MegaPower 100 HP` | 480 | 354 |
| `MegaPower 250 HP` | 1,200 | 885 |
| `MegaPower 500 HP` | 2,400 | 1,770 |
| `MegaPower 750 HP` | 3,600 | 2,655 |
| `MegaPower 1000 HP` | 4,800 | 3,540 |
| `MegaPower 2500 HP` | 12,000 | 8,851 |
| `MegaPower 5000 HP` | 24,000 | 17,702 |
| `MegaPower 10000 HP` | 48,000 | 35,403 |
| `MegaPower 20000 HP` | 96,000 | 70,806 |
| `MegaPower 30000 HP` | 144,000 | 106,209 |

The full list is `eng_100.sii`, `eng_150.sii`, `eng_200.sii`, …, `eng_30000.sii`.

---

## Torque curve

All engines share the same normalized `torque_curve`:

| RPM | Factor | Meaning |
| ---: | ---: | --- |
| 300 | 0.0 | Idle start |
| 440 | 0.1 | Low-RPM damping (reduces launch jump) |
| 1000 | 1.0 | Peak torque begins |
| 1500 | 1.0 | Peak torque ends |
| 2100 | 0.7 | High-RPM falloff |
| 2500 | 0.0 | Rev limit |

Why: with extreme torque, the Prism3D physics can spin the wheels or jump at very low RPM. Limiting the low-RPM factor keeps acceleration controllable.

---

## Engine attributes

| Attribute | Value | Notes |
| --- | --- | --- |
| `name` | `MegaPower <hp> HP` | Shown in the engine list |
| `price` | `2` | All engines cost the same |
| `unlock` | `0` | Available from level 1 |
| `info[]` | `<hp> @@hp@@ (<torque> @@nm@@)` | Summary line in the UI |
| `icon` | `engine_01` | Base-game engine icon (ETS2 and ATS) |
| `torque` | `int(hp × 4.8)` | Nm |
| `volume` | `16.0` | Engine displacement value |
| `rpm_idle` | `650` | Idle RPM |
| `rpm_limit` | `2500` | Maximum RPM |
| `rpm_limit_neutral` | `2500` | Maximum RPM in neutral |
| `rpm_range_low_gear` | `(1000, 1500)` | Low gear range |
| `rpm_range_high_gear` | `(1100, 1500)` | High gear range |
| `rpm_range_power` | `(1000, 1500)` | Peak power range |
| `rpm_range_engine_brake` | `(1500, 2500)` | Engine brake range |
| `engine_brake` | `2.0` | Engine brake strength |
| `resistance_torque` | `250` | Engine resistance torque |
| Sound | `@include "sound.sui"` | Uses the truck's original sound set |

---

## Example engine file

Example: `def/vehicle/truck/kenworth.w900/engine/eng_30000.sii`

```text
SiiNunit
{
accessory_engine_data : eng_30000.kenworth.w900.engine
{
	name: "MegaPower 30000 HP"
	price: 2
	unlock: 0
	info[]: "30000 @@hp@@ (144000 @@nm@@)"
	icon: "engine_01"

	torque: 144000
	volume: 16.0

	# Custom torque curve to handle extreme power
	torque_curve[]: (300, 0)
	torque_curve[]: (440, 0.1)
	torque_curve[]: (1000, 1)
	torque_curve[]: (1500, 1)
	torque_curve[]: (2100, 0.7)
	torque_curve[]: (2500, 0)

	rpm_idle: 650
	rpm_limit: 2500
	rpm_limit_neutral: 2500
	rpm_range_low_gear: (1000, 1500)
	rpm_range_high_gear: (1100, 1500)
	rpm_range_power: (1000, 1500)
	rpm_range_engine_brake: (1500, 2500)
	engine_brake: 2.0
	resistance_torque: 250

@include "sound.sui"
}
}
```

---

## Naming rules

| Element | Rule | Example |
| --- | --- | --- |
| Folder | `def/vehicle/truck/<truck>/engine/` | `def/vehicle/truck/kenworth.w900/engine/` |
| File name | `eng_<hp>.sii` | `eng_750.sii` |
| Unit name | `eng_<hp>.<truck>.engine` | `eng_750.kenworth.w900.engine` |
| Truck | Real internal name from the game | `intnational.lonestar`, `mercedes.actros2014` |

The validator (`scripts/validate.py`) checks all of these rules for every one of the 26,955 files.

---

## Stock engine overrides (ATS)

The ATS package also includes the 177 stock engine files of the 19 ATS trucks, copied from ATS 1.62.2.2 with `unlock: 0` and no other changes. They keep their original names (for example `isx12.sii`), prices, torque, curves and sounds. The validator checks `unlock: 0` in every stock override. ETS2 stock engines are not changed.

---

## Driving tips

- Start with a moderate engine (for example 750–1500 HP) to get used to the extra torque.
- Use **sequential** or **automatic** gearboxes with smooth shifting; extreme engines can spin the wheels in low gears.
- The 30,000 HP engines are meant for fun and testing. Physics are extreme in any gear.
- Trailer mass is still real: heavy cargo limits acceleration even with high power.

---

## Related pages

- [Compatibility: ETS2](Compatibility-ETS2)
- [Compatibility: ATS](Compatibility-ATS)
- [Mod Structure](Mod-Structure)
- [Scripts and Build](Scripts-and-Build)
