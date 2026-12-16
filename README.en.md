# RobinTouch · Interactive Robin mod

[简体中文](README.md) · **English**　|　[Installation and troubleshooting](docs/INSTALL.en.md)

In free roam in *Zenless Zone Zero*, hold **Alt**, point at the top of Robin’s head, then hold **Y** and move the mouse. She tilts her head, closes her eyes and blushes. Press **U** and leave settings open. Drag either cheek and let go to see her rub that side of her face.

> **Windows · ZZMI**　Download `RobinTouch-ZZMI-20261217.zip` (32.99 MiB) from **Releases → Assets**. GitHub’s **Source code** archives and **Code → Download ZIP** contain documentation only.

## Quick start

1. Enable ZZMI for Zenless Zone Zero in [XXMI Launcher](https://github.com/SpectrumQT/XXMI-Launcher).
2. Extract all seven folders side by side into the ZZMI `Mods` directory. Move any previous installation outside that directory first.
3. Start the game through XXMI and select Robin. If already running through ZZMI, press **F10** to reload. Press **U** to open the settings panel.

| Action | Controls |
| --- | --- |
| Tap or drag in free roam | Hold Alt, aim with the mouse, then tap or hold Y |
| Interact in the fixed-camera character panel | Click or drag with the left mouse button |
| Settings / interaction overlay | U / Shift + U |
| Reload and reset settings | F10 |

## Interactions

| Target | Gesture | Response |
| --- | --- | --- |
| Crown or forehead | Hold and move | Head tilt, closed eyes and a light blush |
| Either cheek | Drag and release | Robin rubs that cheek for about 3 seconds |
| Lips | Tap | Closed-mouth surprise and a blush |
| Either hand | Drag | The shoulder, elbow and wrist follow through inverse kinematics |
| Skirt or hips | Drag | Shy A, with a release animation |
| Chest | Drag / tap | Shy B / C |
| Abdomen | Brief tap | Shy D |

**Keep settings open (U) for cheek rubs, Surprise and Shy A–D** in free roam or on the character screen. Closing settings lets active clips finish and keeps ordinary touch and drag controls available. Press **Shift + U** to highlight the interaction zones in color.

## Motion and physics

Seven motion clips share a 196-node rig. The mod simulates 163 physics bones for hair, fabric and accessories. Clips suppress native breathing and retain native sway by default. The mod uses mod actions and interactions to drive the extra simulation. Choose **原生 + Mod** to include native motion as an input.

When opening an issue, include your versions, scene and steps to reproduce. Hide your UID in screenshots.

This is an unofficial fan project, unaffiliated with the game’s developer or publisher. Characters and original game assets belong to their respective owners.
