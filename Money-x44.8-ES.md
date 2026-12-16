# 💰 Power Extreme Money x44.8 (ES)

[🇬🇧 English](Money-x44.8) · **🇪🇸 Español**

Power Extreme Money x44.8 es un mod complementario para **Euro Truck Simulator 2** y **American Truck Simulator** (v1.58+). Multiplica por **44,8** las ganancias de los trabajos y mantiene igual el resto de la economía. El multiplicador x44.8 es un 60 % más que la versión x28 anterior.

---

## 📦 Paquetes

| Juego | Paquete | Carpeta de instalación |
| --- | --- | --- |
| Euro Truck Simulator 2 | `Power_Extreme_Money_x44.8_ETS2_v1.1.scs` | `Documents/Euro Truck Simulator 2/mod` |
| American Truck Simulator | `Power_Extreme_Money_x44.8_ATS_v1.1.scs` | `Documents/American Truck Simulator/mod` |

Descárgalos en [Releases](https://github.com/jpscalero/power-extreme-engines/releases) o créalos con los scripts.

---

## ✨ Qué cambia

El mod reemplaza `def/economy_data.sii` con el archivo de economía nativo del juego. Solo cinco valores de ingreso se multiplican por 44,8:

| Campo | Qué paga | ETS2 original | ETS2 x44.8 | ATS original | ATS x44.8 |
| --- | --- | ---: | ---: | ---: | ---: |
| `fixed_revenue` | Parte fija de cada trabajo | 600 | 26.880 | 600 | 26.880 |
| `revenue_coef_per_km` | Mercado de fletes y trabajos online/externos | 0,9 | 40,32 | 0,9 | 40,32 |
| `cargo_market_revenue_coef_per_km` | Mercado de carga (tráiler propio) | 1,0 | 44,8 | 1,0 | 44,8 |
| `driver_revenue_coef_per_km` | Trabajos rápidos y conductores contratados (fletes/rápidos) | 0,67 | 30,016 | 0,67 | 30,016 |
| `driver_cargo_market_revenue_coef_per_km` | Conductores contratados (mercado de carga) | 0,70 | 31,36 | 0,77 | 34,496 |

El resto del archivo es idéntico al archivo original de cada juego.

### Trabajos incluidos

- Mercado de fletes: pago por km x44.8 y parte fija x44.8.
- Mercado de carga (tráiler propio): pago por km x44.8 y parte fija x44.8.
- Trabajos rápidos: pago por km x44.8 y parte fija x44.8.
- Conductores contratados: coeficiente de ingreso x44.8 en trabajos tipo flete y de mercado de carga.

### Qué no cambia

- Precio del combustible, consumo y AdBlue.
- Multas, peajes, ferris/trenes, daños de carga y multa por abandonar trabajo.
- Precios de camiones, tráilers, garajes y mejoras; préstamos e intereses.
- Experiencia, bonos de habilidad, bono por nivel y bonos de aparcamiento.
- Dinero inicial, mapa, cargas, camiones, tráilers y empresas.
- Los gastos no se multiplican. Solo los ingresos se multiplican por 44,8.

---

## 📥 Instalación

1. Cierra el juego.
2. Copia el paquete de tu juego en la carpeta `mod` de Documentos.
3. Inicia el juego y abre el **Gestor de Mods**.
4. Pasa **Power Extreme Money x44.8** a la lista de mods activos y confirma.
5. Carga el perfil y abre el mercado de trabajo. Los precios muestran el valor x44.8.

Notas:

- Usa solo **un** mod de economía a la vez. Si otro mod de economía está activo, coloca **Power Extreme Money x44.8** por encima. No combines dos multiplicadores.
- No requiere DLC. Es seguro para perfiles existentes. Las ofertas actualizan su precio al cargar el mod.
- Es independiente de Power Extreme Engines. Los dos mods pueden estar activos a la vez.

---

## 🧪 Compatibilidad

- ETS2 v1.58+ y ATS v1.58+.
- Paquetes separados por juego; no los mezcles.
- Tras un parche grande del juego, regenera desde el nuevo `def/economy_data.sii` (ver [Scripts y compilación](Scripts-y-Compilacion-ES)).

---

## 🔧 Solución de problemas

| Problema | Qué revisar |
| --- | --- |
| El mod no aparece | El archivo está en la carpeta `mod` correcta y termina en `.scs` (no `.zip`). |
| Los precios se ven normales | El mod está activo, por encima de otros mods de economía, y el perfil se recargó. |
| Conflicto de economía | Desactiva otros mods que reemplacen `def/economy_data.sii`. Solo uno puede funcionar. |
| Errores del juego | Busca `economy_data` o `Power Extreme Money` en `game.log.txt`. |

Desinstalar: desactiva el mod en el **Gestor de Mods**, cierra el juego y borra el archivo `.scs`. Los precios vuelven a los valores originales.

---

## Páginas relacionadas

- [Inicio](Inicio-ES)
- [Instalación](Instalacion-ES)
- [Estructura del mod](Estructura-del-Mod-ES)
- [Scripts y compilación](Scripts-y-Compilacion-ES)
- [Cambios](Cambios-ES)
