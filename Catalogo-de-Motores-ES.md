# Catálogo de motores (ES)

Todos los camiones compatibles reciben el mismo catálogo de **599 motores**: de **100 HP** a **30.000 HP** en pasos de **50 HP**.

English version: **[Engine Catalog](Engine-Catalog)**.

---

## Potencia y par motor

Fórmula: **`torque = int(hp × 4.8)`** (Nm).

| Motor | Par (Nm) |
| ---: | ---: |
| `MegaPower 100 HP` | 480 |
| `MegaPower 250 HP` | 1.200 |
| `MegaPower 500 HP` | 2.400 |
| `MegaPower 750 HP` | 3.600 |
| `MegaPower 1000 HP` | 4.800 |
| `MegaPower 2500 HP` | 12.000 |
| `MegaPower 5000 HP` | 24.000 |
| `MegaPower 10000 HP` | 48.000 |
| `MegaPower 20000 HP` | 96.000 |
| `MegaPower 30000 HP` | 144.000 |

La lista completa es `eng_100.sii`, `eng_150.sii`, `eng_200.sii`, …, `eng_30000.sii`.

---

## Curva de par

Todos los motores usan la misma `torque_curve` normalizada:

| RPM | Factor | Función |
| ---: | ---: | --- |
| 300 | 0.0 | Inicio |
| 440 | 0.1 | Amortiguación a bajas RPM (evita el salto de salida) |
| 1000 | 1.0 | Empieza el par máximo |
| 1500 | 1.0 | Termina el par máximo |
| 2100 | 0.7 | Caída a altas RPM |
| 2500 | 0.0 | Límite de revoluciones |

---

## Atributos del motor

| Atributo | Valor | Notas |
| --- | --- | --- |
| `name` | `MegaPower <hp> HP` | Nombre en la lista de motores |
| `price` | `2` | Todos los motores cuestan lo mismo |
| `unlock` | `0` | Disponible desde el nivel 1 |
| `info[]` | `<hp> @@hp@@ (<torque> @@nm@@)` | Resumen en la interfaz |
| `icon` | `engine_01` | Icono de motor del juego base |
| `torque` | `int(hp × 4.8)` | Nm |
| `volume` | `16.0` | Cilindrada |
| `rpm_idle` | `650` | Ralentí |
| `rpm_limit` / `rpm_limit_neutral` | `2500` | Límite de RPM |
| `rpm_range_low_gear` | `(1000, 1500)` | Rango en marchas cortas |
| `rpm_range_high_gear` | `(1100, 1500)` | Rango en marchas largas |
| `rpm_range_power` | `(1000, 1500)` | Rango de potencia máxima |
| `rpm_range_engine_brake` | `(1500, 2500)` | Rango del freno motor |
| `engine_brake` | `2.0` | Fuerza del freno motor |
| `resistance_torque` | `250` | Resistencia del motor |
| Sonido | `@include "sound.sui"` | Sonido original del camión |

---

## Reglas de nombres

| Elemento | Regla | Ejemplo |
| --- | --- | --- |
| Carpeta | `def/vehicle/truck/<truck>/engine/` | `def/vehicle/truck/kenworth.w900/engine/` |
| Archivo | `eng_<hp>.sii` | `eng_750.sii` |
| Unidad | `eng_<hp>.<truck>.engine` | `eng_750.kenworth.w900.engine` |
| Camión | Nombre interno real del juego | `intnational.lonestar`, `mercedes.actros2014` |

El validador (`scripts/validate.py`) comprueba estas reglas en los 26.955 archivos.

---

## Motores de serie (ATS)

El paquete de ATS incluye también los 177 archivos de motor de serie de los 19 camiones de ATS, copiados de ATS 1.62.2.2 con `unlock: 0` y sin otros cambios. Conservan su nombre original (por ejemplo `isx12.sii`), precio, par, curvas y sonidos. El validador comprueba `unlock: 0` en cada motor de serie. Los motores de serie de ETS2 no se cambian.

---

## Consejos

- Empieza con un motor moderado (750–1500 HP) para acostumbrarte al par extra.
- Usa cajas automáticas o secuenciales con cambios suaves; los motores extremos pueden patinar en marchas cortas.
- Los motores de 30.000 HP son para diversión y pruebas. La física es extrema en cualquier marcha.

---

## Páginas relacionadas

- [Compatibilidad ETS2](Compatibilidad-ETS2-ES)
- [Compatibilidad ATS](Compatibilidad-ATS-ES)
- [Preguntas frecuentes](Preguntas-Frecuentes-ES)
