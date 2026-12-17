# 🚀 Power Extreme Engines — Inicio (ES)

![Banner](https://raw.githubusercontent.com/jpscalero/power-extreme-engines/master/banner.png)

Suite de motores de alto rendimiento para **Euro Truck Simulator 2** y **American Truck Simulator** (v1.58+). Añade **599 motores por camión**, de **100 HP a 30.000 HP** en pasos de 50 HP.

> 🇬🇧 English wiki starts at **[Home](Home)**.

---

## 📦 Paquetes

| Juego | Paquete | Camiones | Archivos de motor | Carpeta de instalación |
| --- | --- | ---: | ---: | --- |
| Euro Truck Simulator 2 | `Power_Extreme_Engines_ETS2_v1.1.scs` | 26 | 15.574 | `Documents/Euro Truck Simulator 2/mod` |
| American Truck Simulator | `Power_Extreme_Engines_ATS_v1.1.scs` | 19 | 11.381 + 177 de serie | `Documents/American Truck Simulator/mod` |

Total: **45 camiones** y **26.955 motores MegaPower** entre los dos juegos, más **177 motores de serie sustituidos** en el paquete de ATS.

### 💰 Mod complementario Money x44.8

| Juego | Paquete | Efecto |
| --- | --- | --- |
| Euro Truck Simulator 2 | `Power_Extreme_Money_x44.8_ETS2_v1.1.scs` | Ganancias x44.8 |
| American Truck Simulator | `Power_Extreme_Money_x44.8_ATS_v1.1.scs` | Ganancias x44.8 |

Multiplica por 44.8 la parte fija y todos los coeficientes de ingreso del Mercado de fletes, Mercado de carga, Trabajos rápidos y conductores contratados. Gastos, multas, XP y dinero inicial no cambian. Ver [Money x44.8 (ES)](Money-x44.8-ES).

Descarga los paquetes en [Releases](https://github.com/jpscalero/power-extreme-engines/releases) o créalos desde el código.

---

## ⚡ Inicio rápido

1. Descarga el paquete `.scs` de tu juego.
2. Cópialo en la carpeta `mod` de ese juego en Documentos.
3. Abre el juego, entra en **Gestor de Mods**, activa **Power Extreme Engines** y confirma.
4. Entra en un camión compatible y elige cualquier motor de la lista (MegaPower o de serie). Todos están disponibles desde el nivel 1.
5. Opcional: activa **Power Extreme Money x44.8** para multiplicar por 44.8 todas las ganancias de los trabajos. Ver [Money x44.8 (ES)](Money-x44.8-ES).

Guía completa y solución de problemas: **[Instalación](Instalacion-ES)**.

---

## 📚 Páginas en español

| Página | Contenido |
| --- | --- |
| [Instalación](Instalacion-ES) | Requisitos, pasos, orden de carga, problemas y desinstalación |
| [Compatibilidad ETS2](Compatibilidad-ETS2-ES) | Los 26 camiones de ETS2 con nombre interno y carpeta |
| [Compatibilidad ATS](Compatibilidad-ATS-ES) | Los 19 camiones de ATS con nombre interno y carpeta |
| [Catálogo de motores](Catalogo-de-Motores-ES) | Rango de potencia, par, curva, campos SII y reglas de nombres |
| [Money x44.8 (ES)](Money-x44.8-ES) | Mod de ganancias: valores cambiados, instalación, notas y problemas |
| [Estructura del mod](Estructura-del-Mod-ES) | Repositorio, contenido del `.scs`, carga de motores y manifiesto |
| [Scripts y compilación](Scripts-y-Compilacion-ES) | Generador, empaquetador, validador, opciones y publicación |
| [Pruebas y CI](Pruebas-y-CI-ES) | Pruebas unitarias, validador y workflows de GitHub Actions |
| [Preguntas frecuentes](Preguntas-Frecuentes-ES) | Dudas comunes y respuestas |
| [Cambios](Cambios-ES) | Historial de versiones |
| [Contribuir](Contribuir-ES) | Cómo informar de errores y enviar cambios |

English pages: **[Home](Home)**.

---

## ✨ Características

- **Catálogo completo:** 100 HP – 30.000 HP, paso de 50 HP, 599 motores por camión.
- **Todos los motores desde el nivel 1:** cada motor MegaPower usa `unlock: 0`. El paquete de ATS también desbloquea los 177 motores de serie desde el nivel 1.
- **Curva de par estable:** amortigua la potencia a bajas RPM para reducir saltos y patinaje.
- **Nombres internos correctos:** cada unidad es `eng_<hp>.<truck>.engine` en la carpeta real del camión.
- **Sonidos originales:** cada motor incluye el `sound.sui` del camión.
- **Paquetes separados:** uno para ETS2 y otro para ATS.
- **Mod complementario Money x44.8:** multiplica por 44.8 todas las ganancias de los trabajos con el archivo de economía nativo y cinco valores cambiados.
- **Controles automáticos:** validador, 27 pruebas unitarias y CI en cada push.

### Resumen técnico

| Parámetro | Valor |
| --- | --- |
| Rango de potencia | 100 HP – 30.000 HP |
| Paso de potencia | 50 HP |
| Par motor | 4,8 Nm por HP (30.000 HP = 144.000 Nm) |
| Ralentí / límite RPM | 650 / 2500 RPM |
| Precio | 2 |
| Icono | `engine_01` |
| Plantilla | `scripts/mod_spec.py` |

---

## 🔗 Enlaces del proyecto

- [Repositorio](https://github.com/jpscalero/power-extreme-engines)
- [Releases](https://github.com/jpscalero/power-extreme-engines/releases)
- [Issues](https://github.com/jpscalero/power-extreme-engines/issues/new/choose)
