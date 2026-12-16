# Contribuir (ES)

[🇬🇧 English](Contributing) · **🇪🇸 Español**

Gracias por ayudar a mejorar Antigravity Extreme Engines.

---

## Informar de un error

Usa el [formulario de reporte de error](https://github.com/jpscalero/ets2-antigravity-engines-extreme/issues/new/choose) e incluye:

- Juego (ETS2 o ATS) y versión del juego.
- Versión del mod.
- Camión y HP del motor.
- Qué ocurrió y cómo reproducirlo.
- Líneas relevantes de `Documentos\<juego>\game.log.txt`.

## Sugerir una mejora

Usa el [formulario de sugerencia](https://github.com/jpscalero/ets2-antigravity-engines-extreme/issues/new/choose). Indica si es para ETS2, ATS, los dos juegos o los scripts.

## Enviar un pull request

1. Haz un fork del repositorio y crea una rama.
2. Edita `scripts/mod_spec.py` para camiones, rango de potencia o plantilla. No edites los `.sii` generados a mano.
3. Ejecuta `python scripts/generator.py`.
4. Actualiza la documentación y la wiki en inglés y en español si añades o quitas un camión.
5. Ejecuta todas las comprobaciones:

   ```bash
   python -m unittest discover -s tests -v
   python scripts/validate.py
   python scripts/packer.py
   python scripts/validate.py --packages
   ```

6. No subas archivos `.scs`.
7. Abre el pull request y completa la lista de comprobación.

## Estilo de código

- Python: 4 espacios, solo librería estándar.
- `scripts/mod_spec.py` debe seguir siendo la fuente única de verdad.
- Compatibilidad con ETS2 v1.58+ y ATS v1.58+.
- Actualiza `CHANGELOG.md` y `CHANGELOG.es.md` para cambios visibles.

## Seguridad

No abras un issue público para problemas de seguridad en scripts o workflows. Consulta [SECURITY.es.md](https://github.com/jpscalero/ets2-antigravity-engines-extreme/blob/master/SECURITY.es.md).

## Código de conducta

Sé respetuoso e inclusivo. Consulta [CODE_OF_CONDUCT.es.md](https://github.com/jpscalero/ets2-antigravity-engines-extreme/blob/master/CODE_OF_CONDUCT.es.md).

---

## Páginas relacionadas

- [Scripts y compilación](Scripts-y-Compilacion-ES)
- [Pruebas y CI](Pruebas-y-CI-ES)
- [Preguntas frecuentes](Preguntas-Frecuentes-ES)
