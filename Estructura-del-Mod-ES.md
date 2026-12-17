# Estructura del mod (ES)

[🇬🇧 English](Mod-Structure) · **🇪🇸 Español**

Esta página explica cómo se organizan el repositorio y los paquetes `.scs`.

---

## Estructura del repositorio

```text
power-extreme-engines/
├── .github/
│   ├── ISSUE_TEMPLATE/          # Formularios de error y sugerencias (EN/ES)
│   ├── workflows/
│   │   ├── ci.yml               # Pruebas, comprobación del generador, validación
│   │   └── release.yml          # Crea y publica con tags v*
│   ├── dependabot.yml
│   └── pull_request_template.md
├── docs/
│   ├── COMPATIBILITY.md / COMPATIBILITY.es.md
│   ├── DEVELOPMENT.md / DEVELOPMENT.es.md
│   ├── INSTALL.md / INSTALL.es.md
│   └── WIKI.md / WIKI.es.md
├── mod_files/                   # Archivos fuente de ETS2
│   └── def/vehicle/truck/<truck>/engine/eng_<hp>.sii
├── mod_files_ats/               # Archivos fuente de ATS
│   └── def/vehicle/truck/<truck>/engine/eng_<hp>.sii
├── scripts/
│   ├── mod_spec.py              # Especificación compartida
│   ├── generator.py             # Escribe los archivos de motor
│   ├── packer.py                # Crea los paquetes .scs
│   └── validate.py              # Comprueba manifiesto, fuentes y paquetes
├── tests/
│   └── test_mod.py              # 27 pruebas unitarias
├── manifest.sii                 # Versión y metadatos
├── description.txt              # Descripción del juego (EN/ES)
├── mod_icon.jpg                 # Icono del mod (JPEG 276x162)
├── README.md / README.es.md
├── CHANGELOG.md / CHANGELOG.es.md
├── CONTRIBUTING.md / CONTRIBUTING.es.md
├── SECURITY.md / SECURITY.es.md
├── CODE_OF_CONDUCT.md / CODE_OF_CONDUCT.es.md
└── LICENSE
```

Los `.scs` generados no se guardan en Git (`.gitignore`). Los crea `scripts/packer.py` y el workflow de release.

---

## Contenido del paquete `.scs`

Un `.scs` es un archivo ZIP. Los dos paquetes tienen esta raíz:

```text
manifest.sii
description.txt
mod_icon.jpg
def/
└── vehicle/
    └── truck/
        └── <truck>/
            └── engine/
                ├── eng_100.sii
                ├── eng_150.sii
                ├── ...
                └── eng_30000.sii
```

Ejemplos de rutas:

- ETS2: `def/vehicle/truck/mercedes.actros2014/engine/eng_500.sii`
- ATS: `def/vehicle/truck/freightliner.cascadia2019/engine/eng_500.sii`

El paquete de ETS2 contiene solo las 26 carpetas de ETS2. El de ATS contiene solo las 19 de ATS.

---

## Cómo carga el juego un motor

1. La definición del camión es `def/vehicle/truck/<truck>/data.sii`.
2. El juego lee todos los motores de `def/vehicle/truck/<truck>/engine/`.
3. Cada archivo declara una unidad `accessory_engine_data` llamada `<nombre_archivo>.<truck>.engine`.
4. `@include "sound.sui"` carga la configuración de sonido de la misma carpeta `engine/` de los archivos del juego (sonidos originales del camión). Esta línea debe empezar en la columna 0, sin tabulador ni espacios antes de `@include`.
5. El motor aparece en la lista de motores de ese camión.

Si el nombre de la unidad o la carpeta no coinciden con el nombre interno real del camión, el juego ignora el motor o muestra un error.

---

## Manifiesto y metadatos

`manifest.sii`:

```text
SiiNunit
{
mod_package : .package_data {
	package_version: "1.1"
	display_name: "Power Extreme Engines (ETS2 & ATS, 100-30,000 HP)"
	author: "jpscalero"
	category[]: "tuning_parts"
	icon: "mod_icon.jpg"
	description_file: "description.txt"
}
}
```

- `package_version` es el único sitio donde se cambia la versión. El empaquetador nombra los archivos con ella (`Power_Extreme_Engines_ETS2_v<version>.scs`, `Power_Extreme_Engines_ATS_v<version>.scs`).
- `description.txt` contiene la descripción en inglés y español que muestra el juego.
- `mod_icon.jpg` es el icono del Gestor de Mods. Debe ser un JPEG de exactamente 276x162 px (máximo 1 MB).
- `category[]` usa `tuning_parts`, una de las 18 categorías válidas del Gestor de Mods de SCS.
- Power Extreme Money x44.8 tiene sus propios metadatos en `money_mod/` (`manifest.sii` con `category[]: "other"`, `description.txt`, `mod_icon.jpg`) y sus propios paquetes `Power_Extreme_Money_x44.8_ETS2_v<version>.scs` y `Power_Extreme_Money_x44.8_ATS_v<version>.scs`. Ver [Money x44.8 (ES)](Money-x44.8-ES).

---

## Carpetas de origen

| Juego | Carpeta de origen | Camiones | Archivos de motor |
| --- | --- | ---: | ---: |
| ETS2 | `mod_files/` | 26 | 15.574 |
| ATS | `mod_files_ats/` | 19 | 11.381 + 177 motores de serie |

Las dos carpetas se generan desde `scripts/mod_spec.py`. No edites los `.sii` a mano: el validador compara cada archivo con la plantilla.

### Archivos de Money x44.8

| Juego | Plantilla original | Fuente generada | Ruta en el paquete |
| --- | --- | --- | --- |
| ETS2 | `money_templates/economy_data_ets2.sii` | `money_files/def/economy_data.sii` | `def/economy_data.sii` |
| ATS | `money_templates/economy_data_ats.sii` | `money_files_ats/def/economy_data.sii` | `def/economy_data.sii` |

Los dos archivos los crea `scripts/money_generator.py`. El validador los compara con la salida x44.8 del generador.

---

## Páginas relacionadas

- [Catálogo de motores](Catalogo-de-Motores-ES)
- [Money x44.8 (ES)](Money-x44.8-ES)
- [Scripts y compilación](Scripts-y-Compilacion-ES)
- [Pruebas y CI](Pruebas-y-CI-ES)
