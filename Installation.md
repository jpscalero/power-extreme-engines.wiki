# Installation

This page explains how to install the mod in **Euro Truck Simulator 2** and **American Truck Simulator**.  
Guía en español: **[Instalación](Instalacion-ES)**.

---

## Requirements

- Euro Truck Simulator 2 **or** American Truck Simulator, version **1.58 or newer**.
- The package for your game:

| Game | File |
| --- | --- |
| ETS2 | `Antigravity_Extreme_Engines_ETS2_v1.1.scs` |
| ATS | `Antigravity_Extreme_Engines_ATS_v1.1.scs` |

Get the files from [Releases](https://github.com/jpscalero/ets2-antigravity-engines-extreme/releases).

> **Do not** install both packages in the same game. Only use the file for the game you are playing.

---

## Install steps

1. Close the game.
2. Open the `mod` folder in your Documents folder:
   - **ETS2:** `Documents\Euro Truck Simulator 2\mod`
   - **ATS:** `Documents\American Truck Simulator\mod`
   - If the `mod` folder does not exist, create it.
3. Copy the `.scs` file into the `mod` folder.
   - Do not unpack the `.scs` file.
   - Do not rename it to `.zip`.
4. Start the game and open **Mod Manager**.
5. Find **Antigravity Extreme Engines (ETS2 & ATS, 100-30,000 HP)** in the list on the left.
6. Select it and move it to the active list on the right.
7. Confirm the changes. The game reloads the profile.
8. Go to a truck dealer or your garage, select a supported truck and open the engine list.
9. Choose any **MegaPower** engine. The list goes from 100 HP to 30,000 HP.

The engine works with every supported truck of that game, so you only need one active package.

---

## Load order

- Put this mod **above** other mods that change the same truck engine files.
- It does not change truck models, textures, gearboxes or sounds. It only adds engine definitions.
- You can enable or disable it at any time.

---

## Verify the installation

After the game loads:

1. Open **Mod Manager** and check that the mod is in the active list and has no warning icon.
2. Open a supported truck and check the engine list. You should see engines such as:
   - `MegaPower 100 HP`
   - `MegaPower 750 HP`
   - `MegaPower 5000 HP`
   - `MegaPower 30000 HP`
3. If the game shows an error, open `Documents\<game>\game.log.txt` and search for `Antigravity` or `engine`.

---

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Mod not listed in Mod Manager | Wrong folder or wrong extension | Put the `.scs` in the `mod` folder of the correct game. Keep the `.scs` extension. |
| Mod active but engines not listed | Truck is not supported or internal name changed | Check [Compatibility: ETS2](Compatibility-ETS2) or [Compatibility: ATS](Compatibility-ATS). |
| Engines appear for some trucks only | Modded truck | Third-party trucks are not supported. |
| Game crashes when selecting a truck | Old save used a removed mod | Activate the mod again or change the truck to a stock engine. |
| Conflict with another engine mod | Same truck engine folder | Move this mod above or below the other mod, or disable one of them. |

---

## Uninstall

1. Open **Mod Manager**.
2. Move the mod back to the inactive list and confirm.
3. Close the game.
4. Delete the `.scs` file from the `mod` folder.

If a truck uses a **MegaPower** engine when you remove the mod, buy a stock engine for that truck first. Otherwise the game reports a missing accessory.

---

## Related pages

- [Compatibility: ETS2](Compatibility-ETS2)
- [Compatibility: ATS](Compatibility-ATS)
- [Engine Catalog](Engine-Catalog)
- [FAQ](FAQ)
