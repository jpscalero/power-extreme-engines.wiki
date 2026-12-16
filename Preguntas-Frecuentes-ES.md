# Preguntas frecuentes (ES)

English version: **[FAQ](FAQ)**.

---

## General

### ¿Qué juegos son compatibles?

Euro Truck Simulator 2 y American Truck Simulator, versión 1.58 o superior. Cada juego tiene su propio paquete `.scs`.

### ¿Por qué hay dos archivos `.scs`?

ETS2 y ATS usan carpetas y nombres internos de camión diferentes. El paquete ETS2 tiene los 26 camiones de ETS2 y el paquete ATS tiene los 19 camiones de ATS. Usa solo el paquete de tu juego.

### ¿Cuántos motores hay?

599 motores por camión, de 100 HP a 30.000 HP en pasos de 50 HP. Son 15.574 archivos para ETS2 y 11.381 para ATS (26.955 en total).

### ¿El mod cambia modelos, sonidos o cajas de cambios?

No. Solo añade definiciones de motor. Cada motor usa el sonido original del camión con `@include "sound.sui"`.

### ¿Funciona con otros mods?

Normalmente sí. Si otro mod cambia los motores del mismo camión, pon un mod por encima del otro en el Gestor de Mods o desactiva uno.

### ¿Funciona con camiones moddeados?

No. Solo son compatibles los camiones nativos de SCS indicados en [Compatibilidad ETS2](Compatibilidad-ETS2-ES) y [Compatibilidad ATS](Compatibilidad-ATS-ES).

### ¿Es seguro para mi partida?

El mod solo añade motores. Si lo quitas mientras un camión usa un motor MegaPower, ponle antes un motor original.

### ¿Funciona en multijugador / TruckersMP?

No está diseñado ni probado para TruckersMP ni Convoy. TruckersMP necesita aprobación propia de mods. En Convoy todos los jugadores deben usar la misma versión del mod.

---

## Instalación

### El mod no aparece en el Gestor de Mods

- Comprueba que el archivo está en la carpeta correcta:
  - `Documentos\Euro Truck Simulator 2\mod`
  - `Documentos\American Truck Simulator\mod`
- El archivo debe terminar en `.scs`. No lo renombres a `.zip`.
- No descomprimas el `.scs`.

### El mod está activo pero un camión no tiene motores MegaPower

- Comprueba que el camión está en la lista de compatibilidad.
- Asegúrate de usar el paquete del juego correcto.
- Si el juego se actualizó, el nombre interno del camión puede haber cambiado. Abre un issue con el camión y tu `game.log.txt`.

### ¿Por qué no veo motores por encima de cierta potencia?

La lista tiene 599 entradas. Usa la barra de desplazamiento. El motor más alto es `MegaPower 30000 HP`.

### ¿Se incluyen camiones eléctricos?

Sí: `daf.xf_electric`, `renault.etech_t` (ETS2) y `volvo.vnr_e` (ATS). En el juego base son camiones de Quick Job.

---

## Motores y física

### ¿Por qué el par es tan alto?

El par es **4,8 Nm por HP**. Por ejemplo, 30.000 HP dan 144.000 Nm. Es intencional para el rango de potencia extrema.

### ¿Por qué patinan las ruedas a baja velocidad?

Con mucho par y poca adherencia, las ruedas patinan. La curva de par limita la potencia a bajas RPM: 0% a 300 RPM, 10% a 440 RPM, 100% entre 1000 y 1500 RPM, 70% a 2100 RPM y 0% a 2500 RPM. Empieza con un motor más pequeño (750–1500 HP) para conducir más fácil.

### ¿Todos los motores cuestan 2? ¿Es intencional?

Sí. Todos cuestan lo mismo para poder probar cualquier potencia.

### ¿Puedo cambiar el precio, la curva o las RPM?

Sí. Edita `scripts/mod_spec.py`, ejecuta `python scripts/generator.py` y luego las pruebas y `python scripts/validate.py`. Más detalles en [Scripts y compilación](Scripts-y-Compilacion-ES).

### ¿Por qué `mercedes.actros2014` va sin guion bajo?

Porque ese es el nombre interno real en ETS2. En versiones anteriores del mod se usó `mercedes.actros_2014` y el juego no mostraba esos motores. Está corregido desde la v1.1.

### ¿Por qué `intnational.*` va sin "er"?

Es el nombre interno real que usa SCS para International en ATS (por ejemplo `intnational.lonestar`). Debe coincidir con el juego.

---

## Desarrollo

### ¿Hace falta instalar librerías de Python?

No. Con Python 3.9 o superior es suficiente. Todos los scripts usan solo la librería estándar.

### ¿Qué comandos ejecuto antes de un pull request?

```bash
python -m unittest discover -s tests -v
python scripts/validate.py
python scripts/packer.py
python scripts/validate.py --packages
```

### ¿Cómo publico una versión nueva?

Cambia `package_version` en `manifest.sii`, haz commit y sube un tag `vX.Y`. La acción de release crea y publica los dos `.scs`. Más detalles en [Scripts y compilación](Scripts-y-Compilacion-ES).

### ¿Dónde informo de un fallo?

Usa los [formularios de issue](https://github.com/jpscalero/ets2-antigravity-engines-extreme/issues/new/choose) e incluye juego, versión, camión, HP del motor y las líneas relevantes de `game.log.txt`.

---

## Páginas relacionadas

- [Instalación](Instalacion-ES)
- [Catálogo de motores](Catalogo-de-Motores-ES)
- [Compatibilidad ETS2](Compatibilidad-ETS2-ES)
- [Compatibilidad ATS](Compatibilidad-ATS-ES)
