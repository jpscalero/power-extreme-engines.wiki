# Pruebas y CI (ES)

[🇬🇧 English](Testing-and-CI) · **🇪🇸 Español**

El repositorio tiene un validador, una suite de pruebas unitarias y dos workflows de GitHub Actions.

---

## Pruebas unitarias

Archivo: `tests/test_mod.py` — 27 pruebas con `unittest` de la librería estándar.

```bash
python -m unittest discover -s tests -v
```

| Clase de prueba | Pruebas | Qué comprueba |
| --- | ---: | --- |
| `TestSpec` | 5 | 599 valores de HP de 100 a 30.000; relación de par; listas de camiones sin duplicados; contenido del motor generado; versión del manifiesto |
| `TestRepository` | 6 | Campos del manifiesto; las dos carpetas de origen válidas (45 camiones, 26.955 motores); 177 motores de serie de ATS con `unlock: 0`; el validador detecta un motor de serie bloqueado; todos los camiones en README y docs EN/ES; todos los pares de documentos bilingües existen |
| `TestValidation` | 3 | Detecta nombre de accesorio incorrecto, falta de `sound.sui` y `.scs` corrupto |
| `TestPackaging` | 2 | Crea los dos paquetes en una carpeta temporal y los valida; comprueba el contenido y que no se mezclan archivos ETS2/ATS |
| `TestGenerator` | 1 | El archivo ATS generado es igual al archivo guardado en el repositorio |
| `TestMoney` | 8 | Valores x44.8; plantillas originales; fuentes Money válidas; metadatos válidos; el generador coincide con los archivos guardados; detecta un valor incorrecto; los dos paquetes Money se crean y validan; contenido exacto de los paquetes |

---

## Validador

```bash
python scripts/validate.py
python scripts/validate.py --packages
```

Consulta [Scripts y compilación](Scripts-y-Compilacion-ES) para ver todas las comprobaciones. El validador se usa en los dos workflows.

---

## Workflows

### `CI` — `.github/workflows/ci.yml`

Disparadores: push a `master` y cualquier pull request.

| Paso | Comando |
| --- | --- |
| Pruebas unitarias | `python -m unittest discover -s tests -v` |
| Archivos generados al día | `python scripts/generator.py` y `python scripts/money_generator.py`, y después `git diff --exit-code` |
| Validar fuentes | `python scripts/validate.py` |
| Crear y validar paquetes | `python scripts/packer.py` y después `python scripts/validate.py --packages` |

### `Pack and Release Mod` — `.github/workflows/release.yml`

Disparador: push de un tag que empieza por `v` (por ejemplo `v1.1`).

| Paso | Comando / acción |
| --- | --- |
| Pruebas unitarias | `python -m unittest discover -s tests -v` |
| Validar fuentes | `python scripts/validate.py` |
| Crear paquetes | `python scripts/packer.py` |
| Validar paquetes | `python scripts/validate.py --packages` |
| Publicar release | `softprops/action-gh-release@v2` con `Power_Extreme_Engines_*.scs` |

La release incluye los dos archivos `.scs` y notas automáticas.

### Dependabot

`.github/dependabot.yml` revisa semanalmente las versiones de las GitHub Actions.

---

## Finales de línea

- `.gitattributes` guarda todos los archivos de texto con LF en Git.
- El generador escribe los `.sii` con LF.
- Así Windows y Linux dan el mismo resultado en CI.

---

## Lista antes de hacer commit

```bash
python -m unittest discover -s tests -v
python scripts/validate.py
python scripts/packer.py
python scripts/validate.py --packages
git status
```

---

## Páginas relacionadas

- [Scripts y compilación](Scripts-y-Compilacion-ES)
- [Contribuir](Contribuir-ES)
- [Cambios](Cambios-ES)
