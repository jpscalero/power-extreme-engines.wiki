# Historial de cambios (ES)

[🇬🇧 English](Changelog) · **🇪🇸 Español**

Historial completo con todos los detalles: [CHANGELOG.es.md](https://github.com/jpscalero/ets2-antigravity-engines-extreme/blob/master/CHANGELOG.es.md).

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

### Release
- [v1.1 en GitHub](https://github.com/jpscalero/ets2-antigravity-engines-extreme/releases/tag/v1.1)

---

## v1.0 — 2026-04-30

### Añadido
- Primera versión de Antigravity Extreme Engines.
- 599 motores de 100 HP a 30.000 HP.
- Curvas de par personalizadas para estabilidad.
- Scripts de generación y empaquetado.
- Documentación bilingüe (EN/ES).
- Primer workflow de GitHub Actions.

---

## Sin publicar (herramientas del repositorio)

### Añadido
- Módulo de especificación compartida `scripts/mod_spec.py`.
- Validador `scripts/validate.py`.
- Pruebas unitarias en `tests/test_mod.py`.
- Workflow de CI (`ci.yml`) y workflow de release actualizado.
- Formularios de issues (EN/ES), plantilla de pull request, Dependabot, `.gitattributes` y `.editorconfig`.
- Documentación bilingüe: README, guía de instalación, tablas de compatibilidad, guía de desarrollo, políticas y wiki.

### Cambiado
- El empaquetador lee la versión de `manifest.sii` y acepta `--output-dir`.
- Finales de línea normalizados con `.gitattributes`.

---

## Páginas relacionadas

- [Inicio](Inicio-ES)
- [Scripts y compilación](Scripts-y-Compilacion-ES)
