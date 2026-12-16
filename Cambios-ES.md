# Historial de cambios (ES)

[🇬🇧 English](Changelog) · **🇪🇸 Español**

Historial completo con todos los detalles: [CHANGELOG.es.md](https://github.com/jpscalero/power-extreme-engines/blob/master/CHANGELOG.es.md).

---

## v1.1 — 2026-12-16

### Añadido
- Soporte de American Truck Simulator: 599 motores para los 19 camiones nativos de ATS (`mod_files_ats`).
- Paquetes `.scs` separados para ETS2 y ATS.
- Sonidos originales del camión mediante `@include "sound.sui"`.
- Camiones de ETS2 que faltaban: Renault T, Scania R, Streamline, R 2016, S 2016, S 2024e, Volvo FH16, FH16 2012, FH 2021, FH 2024.

### Corregido
- Carpeta y nombres de accesorio del Mercedes-Benz New Actros: `mercedes.actros_2014` → `mercedes.actros2014`.
- El generador ahora coincide con los archivos publicados y usa los nombres de carpeta correctos.
- El empaquetador crea los dos paquetes con rutas absolutas.
- El workflow de release usa `actions/setup-python`.
- `@include "sound.sui"` empieza en la columna 0 en todos los archivos de motor, como exige el analizador SII.
- Categoría del manifiesto cambiada del valor inválido `engine` a `tuning_parts`.
- El icono del mod es ahora un JPG de 276x162 (`mod_icon.jpg`), el formato que exige el Gestor de Mods.
- El validador comprueba categorías del manifiesto, formato y tamaño del icono y la columna de `@include`.

### Release
- [v1.1 en GitHub](https://github.com/jpscalero/power-extreme-engines/releases/tag/v1.1)

---

## v1.0 — 2026-04-30

### Añadido
- Primera versión de Power Extreme Engines.
- 599 motores de 100 HP a 30.000 HP.
- Curvas de par personalizadas para estabilidad.
- Scripts de generación y empaquetado.
- Documentación bilingüe (EN/ES).
- Primer workflow de GitHub Actions.

---

## Sin publicar (herramientas del repositorio)

### Añadido
- Mod complementario Power Extreme Money x44.8 para ETS2 y ATS: multiplica por 44.8 las ganancias de los trabajos con el archivo de economía nativo y cinco valores cambiados.
- Generador, plantillas originales, metadatos, soporte en empaquetador y validador, y paquetes `Power_Extreme_Money_x44.8_ETS2_v1.1.scs` y `Power_Extreme_Money_x44.8_ATS_v1.1.scs`.
- Documentación de Money x44.8: `docs/MONEY.es.md`, `docs/MONEY.md`, [Money x44.8 (ES)](Money-x44.8-ES) y [Money x44.8](Money-x44.8).
- Módulo de especificación compartida `scripts/mod_spec.py`.
- Validador `scripts/validate.py`.
- 25 pruebas unitarias en `tests/test_mod.py`.
- Workflow de CI (`ci.yml`) y workflow de release actualizado.
- Formularios de issues (EN/ES), plantilla de pull request, Dependabot, `.gitattributes` y `.editorconfig`.
- Documentación bilingüe: README, guía de instalación, tablas de compatibilidad, guía de desarrollo, políticas y wiki.

### Cambiado
- Multiplicador del mod de dinero subido un 40 % de x20 a x28 y después un 60 % a x44.8: mismos cinco valores de ingreso, con x44.8 como nuevo valor por defecto.
- El empaquetador lee la versión de `manifest.sii` y acepta `--output-dir`.
- Finales de línea normalizados con `.gitattributes`.

---

## Páginas relacionadas

- [Inicio](Inicio-ES)
- [Scripts y compilación](Scripts-y-Compilacion-ES)
