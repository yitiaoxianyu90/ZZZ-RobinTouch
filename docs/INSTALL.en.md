# Installation and troubleshooting

[Back to overview](../README.en.md) · [简体中文](INSTALL.md)

> [!WARNING]
> ## Keep the U panel open to trigger long animations
> Press **U** to open settings and **leave the panel open** for cheek rubs, Surprise and Shy A–D. Closing it prevents new long animations from starting.

## Download and install

1. Set up ZZMI for the Windows version of Zenless Zone Zero in [XXMI Launcher](https://github.com/SpectrumQT/XXMI-Launcher). The launcher is separate. Blender, Python, RabbitFX and RobinJointCapture are optional and unnecessary for installation.
2. Open **Releases → Assets** and download `RobinTouch-ZZMI-20261217.zip`. If you only see Markdown files after extraction, return to Assets and select the named attachment.
3. Open the `Mods` folder of your active ZZMI installation. Back up any previous copies of the seven folders below outside `Mods`. Check shared folders for files used by other mods before replacing them.
4. Extract the folders as shown below. Leave unrelated mods in place. No files need to be copied into the game installation.

```text
Mods/
├── RobinActions/
├── RobinBlush/
├── RobinFade/
├── RobinSkeleton/
├── RobinTiltV2/
│   └── Tilt.ini
├── RobinTouch/
└── ZZZPhysics/
```

5. Launch through XXMI or press **F10** if ZZMI is already running. Select Robin in free roam and press **U** to check that the settings panel opens.

## One-minute check

1. Keep the **U** settings panel open. Press **Shift + U** to show interaction zones. Stand still and face the camera.
2. Hold **Alt**, point at Robin’s forehead, then hold **Y** and move sideways. Release **Y**. Her head should tilt and return.
3. Drag one cheek and release. The hand on that side should rise and lower. Press **Shift + U** again to hide the overlay.

## Settings

| In-game label | Default | What it controls |
| --- | --- | --- |
| 物理骨骼 → 长动作时屏蔽原生飘动 | Off | Keep native sway during clips |
| 肢体骨骼 → 长动作时屏蔽原生呼吸 | On | Fade out native breathing during clips and restore it as they end |
| 屏蔽强度、待机淡出、待机恢复 | 100%, 0.50 s, 0.50 s | Strength, fade-out and recovery when suppression is on |
| 动作交叉淡化 | 0.20 s | Crossfade between motion clips |
| 物理驱动 | 仅 Mod | Choose 原生 + Mod to include native motion in the extra simulation |
| 触摸模式 | 自动 | If dragging fails, check whether 仅点击 (tap only) is selected |

Settings last until the next reload. **F10** restores the defaults.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| U does nothing | Confirm that XXMI launched the game and that `Mods/RobinTiltV2/Tilt.ini` exists in the active ZZMI directory. |
| Dragging turns the camera | Hold Alt and use Y in place of the left button. Release Y before Alt. |
| Cheek rubs, Surprise or Shy fail | Open settings with U and leave them open. Closing settings prevents new clips from starting. |
| Abdomen tap fails | In free roam, press Shift + U to find the cyan zone. Release Y within 0.35 seconds and move no more than 6 pixels. |
| Missing parts or misaligned motion | Use all seven folders from one build. Check for duplicate versions or other mods replacing the same model. |
| Problem persists | Continue troubleshooting on your own or ask an AI assistant for help. Include the game and ZZMI versions, archive name, scene, steps you took and what went wrong. Hide your UID and personal information before sharing screenshots. |

## Update or uninstall

Move the old installation outside `Mods` before extracting a complete update. To uninstall, move out the seven installed folders, restore any shared-folder backups and press F10. Keep custom settings separately to avoid overwriting updated files.

## Optional integrity check

Run this command in PowerShell from the download directory. Compare the SHA-256 result with the value below, ignoring capitalization.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\RobinTouch-ZZMI-20261217.zip
```

```text
9b2186caf9b960959f0db33e22360ba4eb1ae7db1df37c10e12d6df47d0e2d18
```
