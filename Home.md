# 📘 Antigravity Engines - Technical Wiki

Welcome to the official technical documentation for the Antigravity Extreme Engine suite.

## 🔬 Physics & Torque Curves
One of the primary challenges with high-horsepower mods in ETS2 is the "launch jump" or "infinite wheelspin" caused by the Prism3D engine physics when encountering massive torque at low RPMs.

### Stability Protocol
Our engines use a specialized `torque_curve` that dampens power at the lowest RPM ranges:
- **300-440 RPM**: 0% to 20% power. This allows for a smooth take-off.
- **1000-1500 RPM**: 100% power (Peak Torque).
- **2100+ RPM**: Gradual drop to 80% to maintain engine longevity and prevent over-revving.

### Torque Calculation
We use a standardized ratio of **4.8 Nm per HP**.
*Example: 30,000 HP = 144,000 Nm.*

## 🚛 Truck Compatibility
The mod is designed to be "plug-and-play" for all vanilla SCS trucks. Each truck has its own internal folder within `def/vehicle/truck/` to ensure no internal conflicts.

### Supported Truck List:
- DAF (2021, XD, XF, Euro 6)
- Iveco (Hi-Way, Stralis, S-Way)
- MAN (TGX, TGX 2020, Euro 6)
- Mercedes-Benz (Actros, New Actros)
- Renault (Magnum, Premium, T)
- Scania (R, Streamline, R 2016, S 2016)
- Volvo (FH16, FH16 2012)

## 🛠 Automation Scripts
We provide two powerful scripts in the `/scripts` directory:

1. **`generator.py`**: Rebuilds all 12,000+ `.sii` files (599 engines x 21+ trucks) in seconds.
2. **`packer.py`**: Automatically compresses the `mod_files` into a game-ready `.scs` file.

---

# 📘 Motores Antigravity - Wiki Técnica

Bienvenido a la documentación técnica oficial de la suite de Motores Extreme Antigravity.

## 🔬 Física y Curvas de Par Motor
Uno de los principales desafíos de los mods de alta potencia en ETS2 es el "salto de salida" o el "patinado infinito" causado por la física del motor Prism3D cuando se encuentra con un par motor masivo a bajas RPM.

### Protocolo de Estabilidad
Nuestros motores utilizan una `torque_curve` especializada que amortigua la potencia en las RPM más bajas:
- **300-440 RPM**: 0% a 20% de potencia. Esto permite un arranque suave.
- **1000-1500 RPM**: 100% de potencia (Par Máximo).
- **2100+ RPM**: Caída gradual al 80% para mantener la longevidad del motor y evitar el exceso de revoluciones.

### Cálculo del Par Motor
Utilizamos una relación estandarizada de **4.8 Nm por CV (HP)**.
*Ejemplo: 30,000 HP = 144,000 Nm.*

## 🚛 Compatibilidad de Camiones
El mod está diseñado para ser "conectar y usar" para todos los camiones nativos de SCS. Cada camión tiene su propia carpeta interna dentro de `def/vehicle/truck/` para asegurar que no haya conflictos internos.

### Lista de Camiones Soportados:
- DAF (2021, XD, XF, Euro 6)
- Iveco (Hi-Way, Stralis, S-Way)
- MAN (TGX, TGX 2020, Euro 6)
- Mercedes-Benz (Actros, New Actros)
- Renault (Magnum, Premium, T)
- Scania (R, Streamline, R 2016, S 2016)
- Volvo (FH16, FH16 2012)

## 🛠 Scripts de Automatización
Proporcionamos dos potentes scripts en el directorio `/scripts`:

1. **`generator.py`**: Reconstruye los más de 12,000 archivos `.sii` (599 motores x 21+ camiones) en segundos.
2. **`packer.py`**: Comprime automáticamente los `mod_files` en un archivo `.scs` listo para el juego.

---
*For further support, please open an issue in the main repository. / Para más ayuda, por favor abra un problema (issue) en el repositorio principal.*