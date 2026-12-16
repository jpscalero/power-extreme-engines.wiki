# Instalación

Esta página explica cómo instalar el mod en **Euro Truck Simulator 2** y **American Truck Simulator**.  
English guide: **[Installation](Installation)**.

---

## Requisitos

- Euro Truck Simulator 2 **o** American Truck Simulator, versión **1.58 o superior**.
- El paquete de tu juego:

| Juego | Archivo |
| --- | --- |
| ETS2 | `Antigravity_Extreme_Engines_ETS2_v1.1.scs` |
| ATS | `Antigravity_Extreme_Engines_ATS_v1.1.scs` |

Descárgalos en [Releases](https://github.com/jpscalero/ets2-antigravity-engines-extreme/releases).

> **No instales** los dos paquetes en el mismo juego. Usa solo el archivo del juego que vas a jugar.

---

## Pasos

1. Cierra el juego.
2. Abre la carpeta `mod` en Documentos:
   - **ETS2:** `Documentos\Euro Truck Simulator 2\mod`
   - **ATS:** `Documentos\American Truck Simulator\mod`
   - Si la carpeta `mod` no existe, créala.
3. Copia el archivo `.scs` en la carpeta `mod`.
   - No descomprimas el archivo `.scs`.
   - No lo renombres a `.zip`.
4. Inicia el juego y abre el **Gestor de Mods**.
5. Busca **Antigravity Extreme Engines (ETS2 & ATS, 100-30,000 HP)** en la lista de la izquierda.
6. Selecciónalo y pásalo a la lista de mods activos de la derecha.
7. Confirma los cambios. El juego recarga el perfil.
8. Ve a un concesionario o a tu garaje, elige un camión compatible y abre la lista de motores.
9. Elige cualquier motor **MegaPower**. La lista va de 100 HP a 30.000 HP.

El motor funciona en todos los camiones compatibles de ese juego, así que solo necesitas un paquete activo.

---

## Orden de carga

- Coloca este mod **por encima** de otros mods que cambien los motores del mismo camión.
- No cambia modelos, texturas, cajas de cambios ni sonidos. Solo añade definiciones de motor.
- Puedes activarlo o desactivarlo cuando quieras.

---

## Comprobar la instalación

1. Abre el **Gestor de Mods** y comprueba que el mod está activo y sin icono de aviso.
2. Abre un camión compatible y mira la lista de motores. Deberías ver motores como:
   - `MegaPower 100 HP`
   - `MegaPower 750 HP`
   - `MegaPower 5000 HP`
   - `MegaPower 30000 HP`
3. Si aparece un error, abre `Documentos\<juego>\game.log.txt` y busca `Antigravity` o `engine`.

---

## Solución de problemas

| Problema | Causa probable | Solución |
| --- | --- | --- |
| El mod no aparece en el Gestor de Mods | Carpeta incorrecta o extensión incorrecta | Pon el `.scs` en la carpeta `mod` del juego correcto. Mantén la extensión `.scs`. |
| Mod activo pero sin motores | Camión no compatible o nombre interno cambiado | Consulta [Compatibilidad ETS2](Compatibilidad-ETS2-ES) o [Compatibilidad ATS](Compatibilidad-ATS-ES). |
| Solo aparecen motores en algunos camiones | Camión moddeado | Los camiones de terceros no son compatibles. |
| El juego falla al elegir un camión | Partida con un mod eliminado | Vuelve a activar el mod o cambia el camión a un motor original. |
| Conflicto con otro mod de motores | Misma carpeta de motor del camión | Cambia el orden en el Gestor de Mods o desactiva uno de los dos. |

---

## Desinstalar

1. Abre el **Gestor de Mods**.
2. Pasa el mod a la lista inactiva y confirma.
3. Cierra el juego.
4. Borra el archivo `.scs` de la carpeta `mod`.

Si un camión usa un motor **MegaPower** al quitar el mod, cómprale antes un motor original. Si no, el juego mostrará un accesorio inexistente.

---

## Páginas relacionadas

- [Compatibilidad ETS2](Compatibilidad-ETS2-ES)
- [Compatibilidad ATS](Compatibilidad-ATS-ES)
- [Catálogo de motores](Catalogo-de-Motores-ES)
- [Preguntas frecuentes](Preguntas-Frecuentes-ES)
