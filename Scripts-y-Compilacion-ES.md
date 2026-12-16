# Scripts y compilación (ES)

[🇬🇧 English](Scripts-and-Build) · **🇪🇸 Español**

Todas las herramientas están en `scripts/` y usan solo la librería estándar de Python. Basta con Python 3.9 o superior.

---

## Requisitos

- Python 3.9+
- Git (solo para clonar y hacer commits)

```bash
git clone https://github.com/jpscalero/power-extreme-engines.git
cd power-extreme-engines
```

No hace falta `pip install`.

---

## Comandos

```bash
# Regenerar todos los .sii de motor (ETS2 y ATS)
python scripts/generator.py

# Ejecutar las pruebas unitarias
python -m unittest discover -s tests -v

# Validar el código fuente
python scripts/validate.py

# Crear los dos paquetes .scs
python scripts/packer.py

# Validar fuentes y paquetes creados
python scripts/validate.py --packages
```

---

## `mod_spec.py` — fuente única de verdad

`scripts/mod_spec.py` contiene todo lo compartido por los demás scripts:

| Constante / función | Función |
| --- | --- |
| `ETS2_TRUCKS` | Diccionario nombre interno → nombre visible (26 camiones) |
| `ATS_TRUCKS` | Diccionario nombre interno → nombre visible (19 camiones) |
| `GAMES` | Metadatos del juego: etiqueta, nombre corto, camiones, carpeta de origen |
| `HP_START`, `HP_END`, `HP_STEP` | `100`, `30000`, `50` |
| `TORQUE_PER_HP` | `4.8` |
| `PRICE`, `ICON`, `RPM_IDLE`, `RPM_LIMIT` | Constantes del motor |
| `ENGINE_TEMPLATE` | Plantilla del `.sii` de motor |
| `horsepowers()` | Devuelve los 599 valores de HP |
| `torque_for(hp)` | Devuelve `int(hp * 4.8)` |
| `render_engine(truck, hp)` | Devuelve el texto completo del `.sii` |
| `engine_rel_path(truck, hp)` | Devuelve `def/vehicle/truck/<truck>/engine/eng_<hp>.sii` |
| `mod_filename(game, version)` | Devuelve el nombre del paquete |
| `read_version(base_dir)` | Lee `package_version` de `manifest.sii` |

---

## `generator.py`

Escribe todos los archivos de motor de ETS2 y/o ATS con `mod_spec.render_engine()`.

| Opción | Valores | Por defecto | Descripción |
| --- | --- | --- | --- |
| `--game` | `ets2`, `ats`, `all` | `all` | Juego(s) a generar |
| `--root` | ruta | raíz del repositorio | Carpeta raíz del repositorio |

Ejemplos:

```bash
python scripts/generator.py --game ets2
python scripts/generator.py --game ats
python scripts/generator.py --root C:/ruta/al/repo
```

Salida esperada:

```text
INFO: [ETS2] Generated 15574 engine files across 26 trucks.
INFO: [ATS] Generated 11381 engine files across 19 trucks.
```

---

## `money_generator.py`

Crea `money_files/def/economy_data.sii` (ETS2) y `money_files_ats/def/economy_data.sii` (ATS) desde las plantillas originales de `money_templates/`. Multiplica los cinco valores de ingreso por `MONEY_MULTIPLIER` (44.8) y deja el resto de líneas igual.

| Opción | Valores | Por defecto | Descripción |
| --- | --- | --- | --- |
| `--game` | `ets2`, `ats`, `all` | `all` | Juego(s) a generar |
| `--root` | ruta | raíz del repositorio | Carpeta raíz del repositorio |

```text
INFO: [ETS2] Generated def/economy_data.sii (x44.8).
INFO: [ATS] Generated def/economy_data.sii (x44.8).
```

---

## `packer.py`

Crea los cuatro archivos ZIP `.scs` (mod de motores + mod Money x44.8) con las carpetas de origen y sus metadatos.

| Opción | Por defecto | Descripción |
| --- | --- | --- |
| `--output-dir` | raíz del repositorio | Carpeta donde crear los `.scs` |
| `--mod` | `engines`, `money`, `all` | `all` | Familia de paquetes a crear |

Los nombres salen de `manifest.sii`:

- `Power_Extreme_Engines_ETS2_v<version>.scs`
- `Power_Extreme_Engines_ATS_v<version>.scs`
- `Power_Extreme_Money_x44.8_ETS2_v<version>.scs`
- `Power_Extreme_Money_x44.8_ATS_v<version>.scs`

Ejemplo:

```bash
python scripts/packer.py --output-dir dist
```

---

## `validate.py`

Comprueba el repositorio y, si se pide, los paquetes.

| Opción | Valores | Por defecto | Descripción |
| --- | --- | --- | --- |
| `--game` | `ets2`, `ats`, `all` | `all` | Juego(s) a validar |
| `--root` | ruta | raíz del repositorio | Carpeta raíz del repositorio |
| `--packages` | opción | desactivada | Valida también los `.scs` de la raíz |

Qué comprueba:

- `manifest.sii`: campos obligatorios, categorías válidas, icono y descripción existentes, icono JPEG de 276x162 (máximo 1 MB), llaves equilibradas.
- Money x44.8: `money_mod/manifest.sii` y metadatos, plantillas originales y `def/economy_data.sii` generado con los cinco ingresos exactamente x44.8.
- Carpetas de camiones: existen todas las esperadas y no hay ninguna inesperada.
- Archivos de motor: exactamente 599 por camión, nombres `eng_100.sii` … `eng_30000.sii`, sin archivos extra.
- Contenido: coincide con la plantilla, el accesorio es `eng_<hp>.<truck>.engine`, el par es `int(hp × 4.8)` y está `@include "sound.sui"` en la columna 0.
- Paquetes (`--packages`): ZIP válido, archivos raíz obligatorios, versión del manifiesto, todas las rutas esperadas, sin rutas extra y contenido válido. También valida los dos paquetes Money x44.8 (archivos exactos, manifiesto, icono y economía).

Salida correcta:

```text
[ETS2] version=1.1 trucks=26 engines=15574
[ATS] version=1.1 trucks=19 engines=11381
[MONEY ETS2] version=1.1 multiplier=x44.8 files=1
[MONEY ATS] version=1.1 multiplier=x44.8 files=1
OK: all checks passed.
```

Con `--packages` cada línea muestra también `package_engines=...`.

El código de salida es `0` si todo va bien y `1` si hay errores.

---

## Tareas comunes

### Cambiar la plantilla del motor

1. Edita `ENGINE_TEMPLATE` o las constantes de `scripts/mod_spec.py`.
2. Ejecuta `python scripts/generator.py`.
3. Ejecuta las pruebas y `python scripts/validate.py`.
4. Haz commit del script y de los archivos regenerados.

### Añadir un camión compatible

1. Añade `"<internal.name>": "<Nombre visible>"` a `ETS2_TRUCKS` o `ATS_TRUCKS` en `scripts/mod_spec.py`.
   El nombre interno es la carpeta dentro de `def/vehicle/truck/` en los archivos del juego.
2. Ejecuta `python scripts/generator.py`.
3. Actualiza `README.md`, `README.es.md`, `docs/COMPATIBILITY.md`, `docs/COMPATIBILITY.es.md` y las páginas de la wiki.
4. Ejecuta las pruebas y el validador. `test_docs_list_all_trucks` comprueba que el camión aparece en README y docs (EN/ES).

### Quitar un camión compatible

1. Borra el camión de `scripts/mod_spec.py`.
2. Borra la carpeta antigua `mod_files*/def/vehicle/truck/<truck>/`.
3. Actualiza la documentación y ejecuta pruebas y validador.

### Publicar una versión nueva

1. Cambia `package_version` en `manifest.sii`.
2. Actualiza `CHANGELOG.md`, `CHANGELOG.es.md` y las versiones de `README.md`, `README.es.md`, `docs/INSTALL.md`, `docs/INSTALL.es.md`, `docs/COMPATIBILITY.md`, `docs/COMPATIBILITY.es.md` y la wiki.
3. Haz commit y push a `master`.
4. Crea y sube un tag:

   ```bash
   git tag -a v1.2 -m "Power Extreme Engines v1.2"
   git push origin v1.2
   ```

5. El workflow `Pack and Release Mod` ejecuta pruebas y validación, crea los dos paquetes y publica la release de GitHub.

---

## Páginas relacionadas

- [Estructura del mod](Estructura-del-Mod-ES)
- [Pruebas y CI](Pruebas-y-CI-ES)
- [Catálogo de motores](Catalogo-de-Motores-ES)
